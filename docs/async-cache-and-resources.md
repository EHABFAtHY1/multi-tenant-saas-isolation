# 4. Queues, cache, storage, and search

A tenant boundary must survive after the HTTP request has ended and when data moves into shared infrastructure.

## 4.1 Background jobs

A queue worker is a separate execution. It does not inherit the request's in-memory context, logged-in user, or database transaction.

A job payload should contain the tenant ID and resource IDs:

```json
{
  "tenantId": "tenant-uuid",
  "orderId": "order-uuid",
  "requestedBy": "user-uuid",
  "correlationId": "trace-uuid"
}
```

Worker algorithm:

1. Validate the payload shape.
2. Load the tenant and verify that it is active.
3. Start a fresh tenant execution context.
4. Load the order using both `tenant_id` and `order_id`.
5. Perform the operation.
6. Write an audit event where appropriate.
7. End the context/transaction even if processing fails.

Never do `findUnique({ where: { id: orderId } })` and assume the job payload is correct. Prefer a tenant-scoped lookup or a composite unique key.

### Retries and idempotency

Queue jobs may run more than once. Use idempotency keys for side effects such as payment capture, shipment creation, and invoice generation. A retry must not duplicate an order, charge, stock decrement, or notification.

### Worker context leakage test

Run a job for Tenant A and then a job for Tenant B in the same worker process. Assert that the second job sees only B's data. Also test a failed A job followed by B to prove cleanup occurs on exceptions.

## 4.2 Redis cache

Tenant-dependent cache keys must include tenant identity:

```text
tenant:{tenantId}:catalog:featured:v1
tenant:{tenantId}:product:{productId}:v1
tenant:{tenantId}:dashboard:orders:v1
```

Cache rules:

- Build keys in one shared helper, not by string concatenation throughout the codebase.
- Include tenant ID and a schema/version suffix.
- Include user/role identity when the cached result is user-permission-specific.
- Invalidate keys on product, stock, promotion, and settings changes.
- Do not cache sensitive authorization decisions longer than the policy allows.
- Never treat a cache hit as proof that the caller is authorized.

A useful test creates the same logical key for two tenants and proves the physical keys differ.

## 4.3 Object storage and media

Use tenant-aware object keys:

```text
tenants/{tenantId}/products/{productId}/{fileId}
tenants/{tenantId}/orders/{orderId}/documents/{fileId}
```

But path prefixes are not authorization. Before serving a file or creating a signed URL:

1. Authenticate the actor if required.
2. resolve the active tenant;
3. load the asset using tenant ID and asset ID;
4. verify the actor can access the owning resource;
5. issue a short-lived signed URL.

Do not accept arbitrary bucket keys from clients.

## 4.4 Search

Every search document should carry a tenant identifier. Every search query must include a mandatory tenant filter that is applied server-side. Do not allow the client to remove or override that filter.

Test both direct document lookup and full-text search. Search indexes are often forgotten because they live outside the relational database.

## 4.5 WebSockets and notifications

Authorize subscriptions to tenant channels after validating membership. A channel name containing a tenant ID is not authorization on its own.

For notifications:
- store tenant ownership;
- verify recipient membership;
- scope unread counts and notification lists;
- include tenant context in queued notification jobs.

## 4.6 Scheduled tasks and exports

Scheduled tasks must explicitly enumerate tenants or operate in a documented platform scope. Exports should be tenant-scoped, generated asynchronously with a tenant ID, stored under tenant-aware object keys, and made available only after an ownership check.

## 4.7 Operational checklist

- [ ] Queue payload includes tenant ID.
- [ ] Worker validates tenant and resource ownership.
- [ ] Job context is fresh and cannot leak between jobs.
- [ ] Retries are idempotent.
- [ ] Cache keys include tenant and relevant authorization dimensions.
- [ ] Object storage keys are tenant-aware and access is checked.
- [ ] Search documents and queries are tenant-scoped.
- [ ] WebSocket subscriptions validate membership.
- [ ] Notifications and exports are tenant-scoped.
