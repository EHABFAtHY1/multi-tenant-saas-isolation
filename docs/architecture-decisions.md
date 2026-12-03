# 6. Architecture decision records

These are the initial decisions for the case study. Revisit them when product requirements or scale change.

## ADR-001: Shared database and shared schema

**Decision:** Start with one PostgreSQL database and shared tables containing a non-null tenant ID.

**Why:** Lower operational overhead, straightforward migrations, and efficient resource use for an early SaaS platform.

**Consequences:** Tenant filtering must be consistent. Composite constraints and RLS are recommended defense-in-depth measures. Noisy-neighbor controls and tenant-specific backup/restore require planning.

**Alternatives:** Separate schema per tenant; separate database per tenant; hybrid placement.

## ADR-002: Modular monolith before microservices

**Decision:** Start with a NestJS modular monolith. Keep domain boundaries explicit: Identity, Tenants, Catalog, Inventory, Customers, Cart, Orders, Promotions, Payments, and Platform Admin.

**Why:** A single deployable unit is easier to develop, test, observe, and secure while the domain is evolving.

**Consequences:** Modules must not bypass each other's application boundaries. If a module is extracted later, tenant identity must be propagated through authenticated service calls and messages.

## ADR-003: Tenant context is resolved by the server

**Decision:** Admin tenant context is established only after authentication and membership validation. Public storefront context is established from a verified domain mapping.

**Why:** A client-supplied tenant ID is mutable and cannot prove authorization.

## ADR-004: Explicit tenant propagation for background work

**Decision:** Every tenant-owned queue message carries tenant ID and resource identifiers. Workers validate ownership and establish a fresh context.

**Why:** In-memory request context does not cross process boundaries.

## ADR-005: Tenant-aware repository boundary

**Decision:** Ordinary tenant services use tenant-aware repositories. Platform-wide access uses separate, explicitly privileged services.

**Why:** Makes tenant filtering visible and reviewable. ORM hooks/extensions may be used as defense in depth but are not the only enforcement.

## ADR-006: PostgreSQL RLS as optional defense in depth

**Decision:** Add RLS after transaction handling, connection pooling, database roles, and integration tests are understood.

**Why:** RLS can catch accidental missing predicates, but unsafe role configuration or session context leakage can undermine it.

## ADR-007: Tenant-aware cache and object paths

**Decision:** Shared cache keys and object storage paths include tenant identity, with authorization checks before data is returned.

**Why:** Shared infrastructure is another data access path and can leak data independently of SQL.

## ADR-008: Money is represented exactly

**Decision:** Store amounts as integer minor units alongside currency code, or use an explicitly chosen exact decimal representation. Never use floating point for money.

**Why:** Binary floating point cannot exactly represent many decimal fractions and can cause financial rounding errors.
