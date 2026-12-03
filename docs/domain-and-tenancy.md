# 1. Domain and tenancy model

This document defines the fictional product used throughout the case study: a multi-tenant e-commerce SaaS.

## 1.1 Actors

| Actor | Scope | Responsibilities |
|---|---|---|
| Platform operator | Entire SaaS | Plans, platform health, tenant lifecycle, audited support |
| Store owner | One or more tenants | Store settings, team, catalog, orders |
| Store staff | Assigned tenant | Role-limited operations |
| Shopper | One storefront | Browse, cart, checkout, view own orders |

A person can belong to multiple tenants. Therefore, a user and a tenant are not a one-to-one relationship. The membership table is the authorization relationship.

## 1.2 Tenant-owned versus platform-owned data

**Platform-owned:** users, tenants, plans, subscriptions, platform audit records, domain verification records (depending on the domain model).

**Tenant-owned:** store settings, products, categories, variants, inventory, customers, addresses, carts, orders, order items, coupons, media assets, tenant audit events.

Some records are associated with a tenant but have global identities. For example, a user can log in once and have memberships in several stores. Do not duplicate the user's identity per store unless there is a deliberate product reason.

## 1.3 Domain relationships

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : joins
    TENANT ||--o{ MEMBERSHIP : has
    TENANT ||--|| STORE : owns
    TENANT ||--o{ CATEGORY : owns
    TENANT ||--o{ PRODUCT : owns
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    TENANT ||--o{ CUSTOMER : owns
    CUSTOMER ||--o{ ADDRESS : has
    TENANT ||--o{ CART : owns
    CART ||--o{ CART_ITEM : contains
    TENANT ||--o{ ORDER : owns
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : sold_as
```

The diagram is conceptual. The database schema must include tenant-aware constraints; a diagram alone does not enforce isolation.

## 1.4 Example scenario

Tenant A is a clothing store and Tenant B is an electronics store.

- A creates product `A-TSHIRT-01`.
- B creates product `B-HEADPHONE-01`.
- A shopper opens `shop-a.example`.
- The API resolves that hostname to Tenant A.
- The product listing query is scoped to Tenant A.
- A checkout request cannot submit a product ID owned by Tenant B.
- The resulting order and order items are all associated with Tenant A.

The important invariant is:

`order.tenant_id = order_item.tenant_id = product.tenant_id`

The database should enforce this relationship where possible.

## 1.5 Tenant lifecycle

Suggested lifecycle:

1. **Provisioning:** create tenant, initial owner membership, store settings, default roles.
2. **Active:** normal storefront and admin operations.
3. **Suspended:** storefront and tenant operations blocked according to business policy; billing/support paths remain explicit.
4. **Deletion requested:** disable access, begin retention/legal-hold checks.
5. **Deletion or anonymization:** follow a documented retention policy and remove tenant-owned data safely.

Do not cascade-delete a tenant's records without considering invoices, payment records, legal retention, backups, and audit requirements.

## 1.6 Authorization is not the same as tenant filtering

Tenant filtering answers: "Does this row belong to the current tenant?"

Authorization answers: "Is this user allowed to perform this action on this resource?"

A store staff member may belong to Tenant A but may not have permission to issue refunds or manage staff. Implement both checks:

- tenant boundary first;
- role/permission policy second;
- resource state/business rules after that.

## 1.7 Public storefront resolution

For public traffic, the host name is a tenant lookup key, not a trusted tenant identifier by itself.

Recommended flow:

1. Normalize the incoming host (lowercase, remove port, handle internationalized domains correctly).
2. Look up an active, verified domain mapping.
3. Resolve the domain to a tenant/store.
4. Reject unknown, unverified, or suspended domains.
5. Establish public storefront context.
6. Scope catalog, cart, promotions, and checkout to that tenant.

Do not trust an arbitrary `X-Tenant-ID` header from the internet. If a trusted reverse proxy provides host metadata, configure trusted proxy handling correctly.

## 1.8 Design exercise

Before coding, answer:

- Can a user belong to multiple stores?
- Can a tenant have multiple storefront domains?
- Are customers shared between stores? This case study assumes they are tenant-scoped.
- Can products be shared between tenants? This case study assumes no.
- Can platform support impersonate a store owner? Prefer time-limited, explicitly authorized, audited support sessions rather than silent impersonation.
- What happens to customer personal data when a tenant closes?

Write the decisions down. Many multi-tenancy bugs begin as ambiguous business rules.
