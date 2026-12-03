# 8. Tenant-safe e-commerce workflows

This guide follows a real shopper journey and shows where tenant identity must be preserved. It is the bridge between the tenancy architecture and the actual e-commerce business.

## 8.1 Storefront request

A shopper visits `https://store-a.example/products`.

1. The edge proxy forwards the original host using a trusted configuration.
2. The application normalizes the host and resolves a verified domain mapping.
3. The mapping identifies Tenant A and its Store.
4. The request receives a public storefront context for Tenant A.
5. Catalog services query only Tenant A's active products.
6. The response includes only public fields; internal cost, stock strategy, and private metadata are not exposed.

A browser-provided `X-Tenant-ID` header must not override the verified host mapping.

## 8.2 Product catalog

Product IDs should be treated as identifiers, not authorization tokens.

A product detail lookup should have the shape:

```sql
SELECT id, name, description, price_minor, currency
FROM products
WHERE tenant_id = $1
  AND id = $2
  AND status = 'ACTIVE';
```

The same rule applies to category filters, product variants, recommendations, and related products. A product recommendation query must not accidentally join products from another tenant.

### SKU and variant rules

A SKU is usually unique within a store, not necessarily across the entire SaaS. Enforce `UNIQUE (tenant_id, sku)`. Decide whether parent product SKUs and variant SKUs share one namespace; if they do, use a unified inventory/SKU table or another database constraint to enforce that rule.

## 8.3 Cart creation and updates

A cart belongs to exactly one tenant. A cart item must reference a product (or variant) belonging to that same tenant.

When adding an item:

1. Resolve tenant from the current storefront context.
2. Load the cart using both tenant ID and cart ID (or create a new cart for that tenant).
3. Load the product using tenant ID and product ID.
4. Confirm the product is active and purchasable.
5. Validate quantity and purchase limits.
6. Store the cart item with the same tenant ID.
7. Recalculate totals on the server.

Never accept a client-provided price as the amount to charge. The browser may send product ID and quantity; the server retrieves the current price and applicable promotion.

## 8.4 Checkout is a security and consistency boundary

Checkout is not just "create an order". It is the point where a cart becomes a financial commitment.

A safe high-level flow:

```mermaid
sequenceDiagram
    participant Shopper
    participant API
    participant Tenant as Tenant Context
    participant DB as PostgreSQL
    participant Pay as Payment Provider
    participant Queue as BullMQ

    Shopper->>API: Submit cart + address + idempotency key
    API->>Tenant: Resolve verified store tenant
    API->>DB: Begin transaction
    API->>DB: Load cart and items for tenant
    API->>DB: Re-read products, prices, promotions, stock
    API->>DB: Reserve/decrement stock safely
    API->>DB: Create order + immutable item snapshots
    API->>DB: Create payment attempt (pending)
    API->>DB: Commit transaction
    API->>Pay: Create provider payment session
    Pay-->>API: Provider reference / redirect
    API->>DB: Save provider reference
    API->>Queue: Enqueue confirmation workflow
    API-->>Shopper: Checkout response
```

The exact payment sequence depends on the provider. Do not hold a database transaction open while waiting for a slow external payment API. Use a payment-attempt state machine, idempotency keys, and provider webhooks to reconcile final payment state.

### Checkout validation rules

- Cart belongs to the resolved tenant.
- Every product and variant belongs to that tenant.
- Product is active and available for sale.
- Price is re-read from the database; never trusted from the client.
- Coupon belongs to the tenant and is valid for this cart.
- Customer and address belong to the tenant (if customer records are tenant-scoped).
- Inventory is reserved/decremented atomically.
- Order, order items, coupon usage, and inventory movements are tenant-scoped.
- Duplicate checkout requests are handled idempotently.

## 8.5 Prevent overselling

A naive sequence of "read stock, then decrement" can oversell when two checkouts happen at the same time.

Use an atomic conditional update or a row lock inside a transaction. Example:

```sql
UPDATE inventory_items
SET available_quantity = available_quantity - $3
WHERE tenant_id = $1
  AND product_variant_id = $2
  AND available_quantity >= $3
RETURNING available_quantity;
```

If no row is returned, there was not enough stock (or the tenant/variant did not match). Treat that as a failed reservation.

For a more advanced inventory model, use stock reservations with expiration, reservation status, and a scheduled release process. Every reservation and movement must carry tenant identity.

## 8.6 Order snapshots

An order should preserve what the shopper actually purchased at checkout time. Product names, SKUs, unit prices, tax values, discount allocation, and currency should be snapshotted into order items.

Do not calculate an old invoice by joining to the current product name or price: merchants can edit catalog data after the order is placed.

The order and its items must share the same tenant. A composite foreign key can enforce that an order item cannot reference another tenant's order or product.

## 8.7 Payment lifecycle

Keep payment state separate from order state. A simplified payment lifecycle:

```text
PENDING -> REQUIRES_ACTION -> AUTHORIZED -> CAPTURED
        -> FAILED
        -> CANCELLED
        -> REFUNDED (after capture)
```

Actual provider states differ. Verify webhook signatures, store provider event IDs to prevent duplicate processing, and make webhook handling idempotent. Resolve the tenant from the stored payment attempt/order relationship; do not trust a tenant ID supplied in an unverified webhook payload.

Never store raw card numbers or CVV. Use a payment provider's hosted checkout or tokenized payment methods.

## 8.8 Coupons and promotions

A coupon code is unique within a tenant, not necessarily globally. Query it with the tenant ID:

```sql
SELECT *
FROM coupons
WHERE tenant_id = $1
  AND code = $2
  AND active = true;
```

Validate expiry, usage limits, eligible products/categories, minimum basket value, customer restrictions, and whether the coupon can be combined with other discounts. Perform usage reservation/consumption atomically to avoid concurrent over-redemption.

## 8.9 Admin dashboard and reporting

A store dashboard may aggregate revenue, order count, refunds, and top products. Every aggregate must be tenant-scoped before grouping.

Unsafe:

```sql
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

Safe:

```sql
SELECT status, COUNT(*)
FROM orders
WHERE tenant_id = $1
GROUP BY status;
```

Exports should run as tenant-aware jobs and write files under tenant-specific object paths. A report generated for one tenant must never be reused as a global cached result.

## 8.10 End-to-end acceptance scenario

Create two stores:

- Tenant A: `store-a.example`, product `TSHIRT-01`, stock 5, price 2500 minor units.
- Tenant B: `store-b.example`, product `PHONE-01`, stock 3, price 15000 minor units.

Verify:

1. Store A host lists only the T-shirt.
2. Store B host lists only the phone.
3. A cart from Store A rejects the phone product ID.
4. A cart from Store B rejects the T-shirt product ID.
5. A checkout for Store A uses the database price, not a browser-submitted price.
6. Two simultaneous purchases cannot sell more than the available stock.
7. Store A's order history and reports do not include Store B.
8. A duplicate checkout request with the same idempotency key does not create a second order or payment attempt.
9. Payment webhook processing updates only the order linked to that provider payment reference.
10. Tenant-specific cache and export artifacts remain isolated.

## 8.11 Important distinction: shopper identity and tenant identity

A shopper's identity is not automatically the same as a tenant's identity. In this case study, customer records are tenant-scoped: the same email address may exist as separate customer records in two stores. This avoids accidental cross-store profile sharing and makes data ownership clear.

If the product later introduces a global shopper account shared across stores, model the global identity separately from each store's customer profile and consent/preferences. Do not quietly turn tenant-owned customer records into globally shared records.
