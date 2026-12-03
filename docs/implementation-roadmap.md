# 7. Implementation roadmap

The project should grow through small vertical slices. Each milestone must include code, tests, and documentation.

## Milestone 0 — Foundation

**Deliverables**
- NestJS + TypeScript application
- PostgreSQL and Redis via Docker Compose
- Prisma schema and migrations
- Environment validation
- Health endpoint
- CI workflow

**Done when**
- A developer can clone the repository, start dependencies, run migrations, run tests, and build the app using documented commands.

## Milestone 1 — Identity and tenant membership

**Deliverables**
- User, Tenant, Membership models
- Authentication
- Tenant selection for admin API
- Membership and tenant status validation
- Request-scoped TenantContext

**Security tests**
- User cannot select a tenant without membership.
- Disabled membership is denied.
- Missing tenant context fails closed.

## Milestone 2 — Store and catalog

**Deliverables**
- Store and verified domain mapping
- Category, Product, ProductVariant
- Tenant-aware CRUD
- Unique SKU per tenant
- Public storefront catalog

**Security tests**
- Same SKU may exist in two different tenants.
- Tenant A cannot read/update/delete Tenant B product.
- Storefront host resolves only its own catalog.

## Milestone 3 — Cart and checkout

**Deliverables**
- Customer and Address
- Cart and CartItem
- Checkout validation
- Inventory reservation
- Order and OrderItem snapshots

**Security tests**
- Cart cannot contain another tenant's product.
- Coupon is tenant-scoped.
- Price and stock are re-read server-side at checkout.
- Order items reference products from the same tenant.

## Milestone 4 — Shared infrastructure

**Deliverables**
- Redis cache key builder
- BullMQ workers
- Tenant-aware object storage abstraction
- Search adapter
- Notification events

**Security tests**
- Cache collision test.
- Queue context leakage test.
- File ownership test.
- Search filter test.

## Milestone 5 — Defense in depth

**Deliverables**
- PostgreSQL RLS policies
- Restricted database application role
- Audit log for privileged support operations
- Rate limits and per-tenant usage metrics

**Security tests**
- Run RLS tests using the production-like app role.
- Verify pooled connections do not retain tenant settings.
- Verify missing tenant setting fails closed.

## Milestone 6 — Production readiness

**Deliverables**
- CI/CD deployment workflow
- Structured logs and trace IDs
- Metrics by tenant without leaking sensitive data
- Backup/restore runbook
- Tenant suspension and deletion runbooks
- Load and noisy-neighbor tests

## Suggested repository structure

```text
src/
  app.module.ts
  common/
    tenant/
    auth/
    database/
    cache/
  modules/
    identity/
    tenants/
    stores/
    catalog/
    inventory/
    customers/
    cart/
    orders/
    promotions/
    payments/
    platform-admin/
  workers/
prisma/
  schema.prisma
  migrations/
test/
  unit/
  integration/
  e2e/
docs/
```

## Definition of done for every tenant-owned feature

- Tenant ownership is represented in the data model.
- Tenant is resolved from a trusted server-side source.
- Reads, updates, deletes, joins, and nested writes are tenant-scoped.
- Cross-tenant relationships are rejected.
- Cache, jobs, files, and events are tenant-aware if used.
- Negative isolation tests exist.
- Logs and metrics include safe correlation/tenant identifiers.
- Documentation and migration notes are updated.
