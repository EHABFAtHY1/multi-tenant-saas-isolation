# 5. Testing and CI enforcement

Multi-tenant isolation is a security property. Tests should be designed to break the boundary deliberately.

## 5.1 Test pyramid

### Unit tests
- Tenant context throws when missing.
- Cache key builder always includes tenant ID.
- Tenant-aware repository refuses to run without context.
- Permission policies distinguish owner, staff, and shopper.

### Integration tests
- Repository queries scope reads, updates, and deletes.
- Composite foreign keys reject cross-tenant relationships.
- RLS blocks cross-tenant reads and writes when enabled.
- Queue worker establishes and clears context.
- Store-domain resolver rejects unverified or inactive domains.

### End-to-end tests
- Tenant A cannot access Tenant B's order by changing the URL ID.
- Tenant A cannot add Tenant B's product to a cart.
- Tenant A cannot apply Tenant B's coupon.
- A storefront host only returns its own catalog.
- Staff permissions are enforced inside the correct tenant.

## 5.2 Essential adversarial test matrix

| Scenario | Setup | Expected |
|---|---|---|
| Cross-tenant read | A requests B order UUID | 404/denied |
| Cross-tenant update | A patches B product | no mutation |
| Cross-tenant delete | A deletes B coupon | no mutation |
| Cross-tenant relation | A order item references B product | DB rejects |
| Missing context | Tenant repository called without context | explicit failure |
| Forged tenant header | Caller changes tenant header | ignored or rejected |
| Invalid membership | User selects tenant they do not belong to | denied |
| Cache collision | A and B request same dashboard key | distinct values |
| Queue context | A job followed by B job in same worker | isolated |
| Failed job cleanup | A job throws, then B job runs | B remains isolated |
| Public domain | unknown/unverified host | rejected |
| Search lookup | A searches for B product | no result |
| File URL | A requests B media asset | denied |
| Platform access | support operator opens tenant record | explicit permission + audit |

## 5.3 Property-based thinking

Instead of testing only fixed IDs, generate multiple tenants and records. For every tenant T, assert:

`results(T) subsetOf recordsOwnedBy(T)`

For every resource R owned by tenant U where U is not T, assert that tenant T cannot read or mutate R.

This is especially useful for list, pagination, sorting, filtering, exports, and nested resources.

## 5.4 CI pipeline

Recommended order:

1. Install dependencies with lockfile.
2. Formatting and lint.
3. Type checking.
4. Unit tests.
5. Database migration validation.
6. Integration tests against a real PostgreSQL service.
7. RLS tests using the same restricted role as the application.
8. E2E tenant-isolation tests.
9. Build container image.
10. Deploy only if all required checks pass.

A pipeline should fail closed. Do not mark isolation tests as optional or silently skip them when the database service is unavailable.

## 5.5 Code review checklist

- Is the tenant derived from trusted server-side resolution?
- Does every tenant-owned query scope by tenant ID?
- Are update/delete predicates tenant-scoped?
- Are nested relations and joins protected?
- Does any raw SQL bypass the repository boundary?
- Does any code disable tenant filtering?
- Does the job payload carry tenant ID?
- Are cache keys tenant-aware?
- Are file and search access checks present?
- Are privileged cross-tenant actions authorized and audited?
- Is there a negative test proving the boundary?

## 5.6 Incident response

If cross-tenant exposure is suspected:

1. Stop the affected endpoint/job or disable the risky feature.
2. Preserve relevant logs and trace IDs.
3. Identify affected tenants, records, and time window.
4. Revoke exposed signed URLs/tokens and invalidate affected cache entries.
5. Fix the root cause and add a regression test.
6. Assess notification and legal obligations with the appropriate team.
7. Document the incident and verify no other access path shares the same flaw.

Do not delete evidence or claim that a cache flush alone resolves a database authorization issue.
