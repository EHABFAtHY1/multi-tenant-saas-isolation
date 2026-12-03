# 2. Tenant resolution and request context

Tenant resolution answers one question: **which tenant is this execution allowed to operate within?**

It must happen before tenant-owned business logic runs.

## 2.1 Two entry points, two resolution strategies

### Admin API

An authenticated user selects a tenant. The server validates the user's active membership in that tenant. The selected tenant ID is not proof of access.

```text
HTTP request
  -> authenticate access token
  -> read selected tenant identifier
  -> load active membership(user_id, tenant_id)
  -> validate tenant status
  -> create request tenant context
  -> controller / service / repository
```

If the membership does not exist or is disabled, deny the request. Do not initialize a context and hope repositories will handle it.

### Public storefront

An anonymous shopper reaches a store domain. The server resolves a verified domain record to an active tenant and creates a public storefront context. Shopper authentication, if present, is separate from store resolution.

```text
HTTP request
  -> normalize host
  -> resolve verified domain
  -> verify tenant/store is active
  -> create storefront context
  -> public catalog / cart / checkout
```

Do not let the public caller override the resolved tenant through a query parameter or arbitrary header.

## 2.2 Context contract

A useful context should be explicit and small:

```ts
export type TenantExecutionContext = {
  tenantId: string;
  source: 'admin-membership' | 'store-domain' | 'background-job';
  actorUserId?: string;
  correlationId: string;
};
```

The `source` field helps with observability and audit decisions. It must not be treated as permission by itself.

## 2.3 Fail-closed behavior

Tenant-owned repositories should throw a clear application error if context is absent. Avoid silently returning all rows or interpreting a missing tenant as a platform administrator.

Platform-wide operations should use separate services and explicit platform permissions.

## 2.4 AsyncLocalStorage in Node.js

Node's `AsyncLocalStorage` can carry context through asynchronous work in one Node.js execution chain. It is useful for request-scoped context, but it is not a security system and does not automatically propagate across processes, queues, HTTP calls, or scheduled jobs.

A simplified context service:

```ts
import { AsyncLocalStorage } from 'node:async_hooks';

export type TenantContextValue = {
  tenantId: string;
  source: 'admin-membership' | 'store-domain' | 'background-job';
  correlationId: string;
};

export class TenantContext {
  private readonly storage =
    new AsyncLocalStorage<TenantContextValue>();

  run<T>(value: TenantContextValue, callback: () => T): T {
    return this.storage.run(value, callback);
  }

  require(): TenantContextValue {
    const value = this.storage.getStore();
    if (!value?.tenantId) {
      throw new Error('TENANT_CONTEXT_MISSING');
    }
    return value;
  }

  tenantId(): string {
    return this.require().tenantId;
  }
}
```

In NestJS, register the context provider as an application-wide provider and make sure the middleware wraps the downstream request pipeline. The exact middleware/guard order matters: authentication and membership validation must complete before trusted tenant context is established.

## 2.5 Avoid these mistakes

- Reading `tenant_id` from a request body and trusting it.
- Creating context before validating membership.
- Treating a UUID as secret or unguessable authorization.
- Using a global mutable variable for the current tenant.
- Reusing one mutable context object across concurrent requests.
- Assuming AsyncLocalStorage crosses queue or process boundaries.
- Treating a platform admin as an ordinary tenant member.

## 2.6 Request context versus authorization

Context tells code which tenant is active. It does not prove that every user in that tenant can perform every action.

For example, a warehouse staff member may read inventory but cannot change billing settings. Use role/permission checks in addition to tenant scoping.

## 2.7 Operational checklist

- [ ] Admin tenant is derived from a verified membership.
- [ ] Public tenant is derived from a verified domain mapping.
- [ ] Suspended tenants are blocked according to policy.
- [ ] Missing context fails closed.
- [ ] Context contains a correlation ID.
- [ ] No mutable cross-request singleton state is used.
- [ ] Queue jobs establish a fresh context from their validated payload.
- [ ] Privileged platform operations are separate and audited.
