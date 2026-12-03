# Multi-Tenant E-Commerce SaaS — Architecture Case Study

> A practical engineering case study about designing one e-commerce platform that serves many independent stores without allowing one store to read, modify, or infer another store's data.

**Status:** Architecture and implementation guide  
**Primary stack:** NestJS, TypeScript, PostgreSQL, Prisma, Redis, BullMQ, Docker, Jest  
**Architecture style:** Modular monolith first, with explicit tenant boundaries

---

## 1. The business problem

Imagine a company building an e-commerce SaaS product. Instead of building a separate online store for every merchant, the company offers one platform where each merchant can create and manage their own store.

We will call each merchant account a **tenant**.

- Store A sells clothes.
- Store B sells electronics.
- Store C sells handmade products.

All stores use the same application and initially share the same PostgreSQL database. Each store has its own products, customers, carts, orders, discounts, settings, staff, and reports.

The platform operator owns the SaaS platform. A store owner manages one tenant. A staff member may be invited to a tenant and receive limited permissions. A shopper visits a store's public storefront and should only interact with that store's catalog and checkout.

The central requirement is not simply to add a `tenant_id` column. It is:

> Every operation must execute within a verified tenant boundary, across HTTP requests, database queries, background jobs, caches, files, search, and real-time events.

A missing tenant filter can expose customer information, orders, addresses, revenue, inventory, or discount codes. That is a security incident, not just a filtering bug.

## 2. What we are building

This repository treats the e-commerce platform as a complete case study. It explains the business model, threat model, architecture decisions, data model, request lifecycle, isolation strategy, testing strategy, and delivery plan.

### Core capabilities

| Domain | Example capabilities | Tenant-owned? |
|---|---|---|
| Store | Store profile, domain, theme, settings | Yes |
| Catalog | Products, variants, categories, media | Yes |
| Inventory | Stock levels, reservations, movements | Yes |
| Customers | Customer profiles and addresses | Yes |
| Cart | Active carts and cart items | Yes |
| Orders | Checkout, order items, status history | Yes |
| Promotions | Coupons and discount rules | Yes |
| Payments | Payment attempts and provider references | Yes |
| Staff | Tenant memberships and roles | Membership is tenant-scoped |
| Platform | Plans, billing, platform operators | Platform-level |

A shopper does not necessarily need an authenticated account to browse a store. The storefront's tenant is resolved from a verified hostname or store slug. For dashboard operations, the tenant is selected from the authenticated user's memberships and validated on every request.

## 3. The architecture in one picture

```mermaid
flowchart TB
    A[Storefront / Admin Dashboard] --> B[API Gateway / NestJS]
    B --> C[Authentication]
    C --> D[Tenant Resolution + Membership Check]
    D --> E[Tenant Context]
    E --> F[Application Modules]
    F --> G[(PostgreSQL)]
    F --> H[(Redis Cache)]
    F --> I[BullMQ Queue]
    I --> J[Background Workers]
    J --> G
    J --> H
    F --> K[Object Storage]
    F --> L[Search Index]
```

The **Tenant Context** is the trusted identity of the tenant for the current execution. It is created only after validation. It is not trusted merely because a client sent a `tenant_id`.

### Main design principles

1. **Resolve, then trust:** derive tenant access from a verified domain or authenticated membership.
2. **Fail closed:** tenant-owned operations must fail if no tenant context exists.
3. **Enforce at multiple layers:** application checks, database constraints, and optionally PostgreSQL Row-Level Security.
4. **Carry context across async boundaries:** queue messages contain an explicit tenant identifier.
5. **Namespace shared resources:** cache keys, object paths, search documents, and event channels include tenant identity.
6. **Test negative cases:** prove that Tenant A cannot access Tenant B's resources.
7. **Keep platform access explicit:** cross-tenant support and reporting use dedicated privileged paths with audit trails.

## 4. Tenancy model and isolation choice

This case study starts with a **shared database, shared schema** model:

- All tenants use the same PostgreSQL database.
- Tenant-owned tables contain a non-null `tenant_id`.
- Queries are scoped to the current tenant.
- Composite foreign keys prevent records from being connected across tenants.
- PostgreSQL RLS can provide a second enforcement layer.

This is a practical starting point for a growing SaaS because it keeps operations and migrations manageable. It is not automatically the right choice for every business. Dedicated schemas or databases may be appropriate for enterprise customers, regulatory requirements, data residency, or noisy-neighbor isolation.

See [Architecture decisions](docs/architecture-decisions.md).

## 5. The request lifecycle

For an admin request such as `GET /admin/orders`:

1. The client sends its access token and selected tenant identifier.
2. Authentication verifies the user.
3. Tenant resolution checks that the requested tenant is active and that the user has an active membership.
4. The server creates a request-scoped tenant context.
5. The controller calls the application service.
6. The repository applies the tenant boundary to every tenant-owned query.
7. The database constraints and optional RLS provide additional protection.
8. The response contains only data authorized for that tenant.

The client-supplied tenant identifier is a **selection**, not proof of authorization.

For a public storefront request, the server resolves the store using a verified host/domain mapping. A slug or hostname must map to an active store; the client must not be able to switch the tenant by changing an arbitrary header.

## 6. Data model at a glance

The main relationship is:

```text
Tenant
 ├── Store
 ├── Membership ── User
 ├── Category
 ├── Product ── ProductVariant
 ├── InventoryItem
 ├── Customer ── Address
 ├── Cart ── CartItem
 ├── Order ── OrderItem
 ├── Coupon
 └── MediaAsset
```

A tenant-owned row carries `tenant_id`. Child records should also carry `tenant_id` when doing so allows the database to enforce same-tenant relationships with composite foreign keys.

For example, an order item should not be able to reference a product belonging to another tenant, even if application code accidentally passes the wrong product ID.

The illustrative Prisma model is in [prisma/schema.prisma](prisma/schema.prisma).

## 7. Where isolation bugs happen

### 7.1 ORM queries versus raw SQL

An ORM extension or repository convention can help scope normal queries, but raw SQL, reporting queries, bulk updates, and alternate data access paths can bypass it.

Unsafe:

```sql
SELECT SUM(total_amount) FROM orders;
```

Tenant-scoped:

```sql
SELECT SUM(total_amount)
FROM orders
WHERE tenant_id = $1;
```

Do not assume an ORM-level filter protects every query. Review every raw query and bulk operation.

### 7.2 Background jobs

A queue worker does not inherit the HTTP request's authentication or in-memory context. Every tenant-owned job must carry a tenant ID in its payload, validate the referenced resources against that tenant, establish a fresh context for the job, and clear it after processing.

### 7.3 Cache collisions

A cache key such as `catalog:featured` is unsafe if the value differs by tenant. Prefer:

```text
tenant:{tenantId}:catalog:featured:v1
```

The tenant prefix is necessary but not sufficient: authorization-sensitive values must still be computed from verified context.

### 7.4 Files, search, and real-time events

Use tenant-aware object paths, verify ownership before issuing signed URLs, filter search queries by tenant, and authorize WebSocket subscriptions against tenant membership. A folder name or search filter alone is not an authorization boundary.

## 8. Security model

### Threats this project addresses

- Insecure direct object references (IDOR): a user changes an order ID to another tenant's order.
- Missing tenant predicates in SQL or ORM queries.
- Cross-tenant relationships, such as an order item referencing another store's product.
- Stale tenant context in long-lived queue workers.
- Shared cache keys returning another store's data.
- Public storefront host/slug resolution mistakes.
- Over-privileged support or reporting endpoints.
- File, search, notification, and WebSocket leakage.

### Security rules

- Never accept a tenant ID as authorization proof.
- Verify tenant membership and role on every protected admin request.
- Do not expose unscoped repository methods to ordinary application services.
- Treat platform administration as a separate permission boundary.
- Audit privileged cross-tenant access.
- Avoid logging secrets, payment credentials, or unnecessary customer data.
- Use provider tokenization; do not store raw card data.

## 9. Testing strategy

A green happy-path test is not enough. The suite must prove the negative cases.

| Test | Expected result |
|---|---|
| Tenant A lists orders | Only A's orders |
| Tenant A requests B's order by ID | 404 or consistent access denial |
| Tenant A updates B's product | No change to B's product |
| Tenant A creates order with B's product ID | Rejected |
| Request has no tenant context | Fails closed |
| Job has missing/invalid tenant ID | Fails safely |
| Worker processes A then B | No context leakage |
| A and B use same logical cache key | Different physical keys |
| Public host maps to inactive store | Rejected |
| Search query omits tenant filter | Test or review gate catches it |
| Platform support accesses tenant data | Explicit permission and audit event |

See [Testing and CI guide](docs/testing-and-ci.md).

## 10. How to read and implement this case study

The guide is deliberately incremental. Implement the smallest safe vertical slice before adding every infrastructure component.

1. [Domain and tenancy model](docs/domain-and-tenancy.md)
2. [Tenant resolution and request context](docs/tenant-resolution.md)
3. [Database isolation and relational integrity](docs/database-isolation.md)
4. [Queues, cache, storage, and search](docs/async-cache-and-resources.md)
5. [Tenant-safe e-commerce workflows](docs/ecommerce-workflows.md)
6. [Testing and CI enforcement](docs/testing-and-ci.md)
7. [Architecture decisions](docs/architecture-decisions.md)
8. [Implementation roadmap](docs/implementation-roadmap.md)

### Recommended implementation milestones

- **M0 — Foundation:** NestJS app, PostgreSQL, Prisma, Docker, configuration.
- **M1 — Identity:** users, tenants, memberships, roles, tenant resolution.
- **M2 — Catalog:** products, variants, categories, tenant-safe CRUD.
- **M3 — Commerce:** customers, carts, checkout, orders, inventory.
- **M4 — Shared infrastructure:** Redis, BullMQ, storage, search.
- **M5 — Defense in depth:** PostgreSQL RLS, audit logs, security tests.
- **M6 — Delivery:** CI pipeline, observability, deployment and runbooks.

## 11. Non-goals and honest limitations

This repository is an educational engineering case study, not a certified payment platform or a claim of production security. Payment integration should use a PCI-compliant provider and tokenized payment methods. RLS must be configured and tested with the actual database roles and connection-pooling strategy. Security depends on the complete implementation, deployment configuration, secrets management, and operational practices—not documentation alone.

## 12. Glossary

- **Tenant:** An independent merchant/store account on the SaaS platform.
- **Tenant isolation:** The guarantee that a tenant cannot access another tenant's data.
- **Tenant context:** Verified tenant identity for one request or background execution.
- **IDOR:** Accessing an object by changing its identifier without proper authorization.
- **RLS:** PostgreSQL Row-Level Security, which restricts visible or modifiable rows.
- **Noisy neighbor:** One tenant consuming disproportionate shared resources and affecting others.

---

**The core lesson:** Multi-tenancy is not a column, a middleware, or an ORM feature. It is an end-to-end security property that must survive every path through the system.
