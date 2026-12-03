# 3. Database isolation and relational integrity

The database is the most important shared boundary in this design. Application-level filters are necessary, but relational constraints and PostgreSQL Row-Level Security can add independent protection.

## 3.1 Shared database, shared schema

Each tenant-owned table has a non-null `tenant_id`.

Example:

```sql
CREATE TABLE products (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  sku TEXT NOT NULL,
  name TEXT NOT NULL,
  price_minor BIGINT NOT NULL CHECK (price_minor >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, id),
  UNIQUE (tenant_id, sku)
);

CREATE INDEX products_tenant_created_idx
  ON products (tenant_id, created_at DESC);
```

Store money as integer minor units (for example, cents/piastres) or an exact decimal type with a documented currency strategy. Never use floating-point values for monetary calculations.

## 3.2 Composite foreign keys prevent cross-tenant references

Suppose an order item references a product. A plain foreign key on `product_id` proves that the product exists, but not that it belongs to the same tenant.

Use a composite key:

```sql
ALTER TABLE products
  ADD CONSTRAINT products_tenant_id_id_unique
  UNIQUE (tenant_id, id);

CREATE TABLE order_items (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  order_id UUID NOT NULL,
  product_id UUID NOT NULL,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  unit_price_minor BIGINT NOT NULL CHECK (unit_price_minor >= 0),

  FOREIGN KEY (tenant_id, order_id)
    REFERENCES orders (tenant_id, id),

  FOREIGN KEY (tenant_id, product_id)
    REFERENCES products (tenant_id, id)
);
```

The referenced table must have a matching unique constraint on the referenced column pair. Apply this pattern to tenant-owned relationships where practical: cart items, order items, inventory, coupons, and media ownership.

## 3.3 Always scope reads and writes

Safe query shape:

```sql
SELECT id, sku, name, price_minor
FROM products
WHERE tenant_id = $1 AND id = $2;
```

For update/delete, include tenant ID in the predicate too:

```sql
UPDATE products
SET name = $3
WHERE tenant_id = $1 AND id = $2;
```

Avoid fetching by ID first and relying on a later check if the data can be scoped at the database query itself.

## 3.4 PostgreSQL Row-Level Security

RLS can enforce tenant filtering inside PostgreSQL. It is defense in depth, not a replacement for authorization or correctly scoped application code.

Illustrative policy:

```sql
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE products FORCE ROW LEVEL SECURITY;

CREATE POLICY products_tenant_policy
ON products
USING (
  tenant_id = current_setting('app.tenant_id', true)::uuid
)
WITH CHECK (
  tenant_id = current_setting('app.tenant_id', true)::uuid
);
```

Set the tenant value transaction-locally:

```sql
BEGIN;
SELECT set_config('app.tenant_id', 'TENANT_UUID', true);
SELECT * FROM products;
COMMIT;
```

The third argument to `set_config` makes the setting local to the transaction. This is important with pooled connections. Do not use a session-level setting that may survive and be observed by the next request borrowing the same connection.

### RLS caveats

- Use a non-owner application role without `BYPASSRLS`.
- Table owners normally bypass RLS unless `FORCE ROW LEVEL SECURITY` is enabled.
- Superusers and roles with `BYPASSRLS` can bypass policies.
- Every tenant-owned table needs a policy.
- A missing or invalid setting should result in no tenant rows / a safe failure, not an unrestricted query.
- Verify behavior with the exact role and connection pool used in production.
- Ensure every query in the transaction uses the same connection.
- Background jobs must set their own transaction-local tenant context.

A custom PostgreSQL setting is not cryptographically trustworthy against a fully compromised application role that can arbitrarily set it. RLS primarily protects against accidental omission of tenant predicates. Stronger threat models may require separate database credentials or databases.

## 3.5 Prisma considerations

Prisma does not automatically add tenant predicates to every query. Use tenant-aware repository functions or a carefully designed Prisma Client extension, and do not expose an unscoped client to ordinary tenant services.

Even with an extension:
- audit raw SQL calls;
- audit nested writes and relation filters;
- scope update/delete operations;
- test every supported query operation;
- use database constraints as a second layer.

## 3.6 Index design

Tenant-scoped queries commonly filter by tenant first. Candidate indexes include:

- `(tenant_id, created_at)` for recent orders;
- `(tenant_id, status, created_at)` for order dashboards;
- `(tenant_id, sku)` unique for product SKU;
- `(tenant_id, customer_id, created_at)` for customer order history.

Do not add indexes blindly. Check query plans and actual workload.

## 3.7 Migrations and backfills

When adding tenancy to an existing single-tenant application:

1. Add nullable `tenant_id` columns.
2. Create or map the initial tenant.
3. Backfill existing records deterministically.
4. Verify no orphaned or ambiguous records remain.
5. Add tenant-aware indexes and constraints.
6. Make `tenant_id` non-null.
7. Enable RLS only after policies and application transaction handling are verified.
8. Deploy with a rollback and data-recovery plan.

Never make `tenant_id` nullable as a permanent shortcut for tenant-owned records.
