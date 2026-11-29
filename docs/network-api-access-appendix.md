# Appendix — Network Operations API access and enforcement

[← Back to the main README](../README.md#2-users-and-their-access)

This appendix covers **only** authorization for the fictional **Network Operations API**. It explains the four endpoints, caller permissions, denied requests, and how the API and PostgreSQL row-level security (RLS) work together. It does not cover the other downstream systems or the five authentication patterns in detail.

## One API, four endpoints

| ID | Operation | REST endpoint |
|---|---|---|
| 🟩 **01** | Asset status | `GET /assets/{id}/status` |
| 🟦 **02** | Diagnostics | `GET /assets/{id}/diagnostics` |
| 🟧 **03** | Create ticket | `POST /tickets` |
| 🟪 **04** | Health summary | `GET /network/health-summary` |

**An authenticated caller is not automatically authorized for every endpoint.** Access is explicitly granted by endpoint, region and—where applicable—response fields.

## Permissions by caller

| Caller | Permitted endpoints | Data limits |
|---|---|---|
| **Sarah — National Admin** | 01, 02, 03 | All states |
| **James — VIC Engineer** | 01, 02, 03 | **VIC only** |
| **Emma — Service Desk** | 01 | All states; **basic status fields only** |
| **David — Network Monitoring Analyst** | None | Uses the separate NetworkMonitor vendor service |
| **Oliver — Platform Analyst** | None | Uses the separate Platform Health API |
| **Entra Service Account (M2M)** | 04 | Health summary only; no individual asset records |
| **AWS Service Account (using IAM Role, M2M)** | 04 | Health summary only; no individual asset records |

**Default deny:** Anything not listed is rejected, even if the caller can authenticate to AgentCore or another downstream system.

## Where each rule is enforced

| Layer | Responsibility |
|---|---|
| **AgentCore Gateway** | Validates the configured inbound identity and can restrict invocation of the corresponding MCP tool. A Gateway permission does **not** automatically authorize the backend API. |
| **Network Operations API authentication** | Validates the **API-audience access token**, its issuer, expiry and applicable delegated scope or application permission. An AWS role used to invoke a Gateway is not a substitute for this token. |
| **Network Operations API authorization** | Maps the verified caller to allowed **endpoint IDs**, permitted **states** and permitted **response fields**. Rejects forbidden operations and ensures restricted fields are not returned. |
| **PostgreSQL RLS** | Independently constrains asset rows to the **trusted state context** set by the API, for example `VIC` for James. It does not validate OAuth tokens itself. |

**For user-specific state restrictions, authenticate the caller first.** The API validates the user's API-audience token, maps the verified identity to allowed states using server-side entitlements, and sets the database's trusted RLS context. **RLS does not authenticate the human or read the OAuth token itself.** Service-account or database-role-based RLS designs can use other trusted identity contexts; a human sign-in is not a universal PostgreSQL RLS requirement. Never trust a caller-supplied state header. RLS is defence in depth alongside API checks; it does not by itself hide disallowed response fields.

## Why Cedar alone is not sufficient for this design

**Cedar is a tool-authorization control, not an automatic substitute for downstream identity and data authorization.** A rule at G1 can check that James may invoke the diagnostics tool and can reject a request that explicitly asks for an unauthorized state. However:

1. **The API still needs trusted caller context.** A successful Gateway tool authorization does not automatically provide the backend API with James's verified identity or his full entitlement set.
2. **RLS needs a trusted state value.** PostgreSQL does not understand the Cedar decision or the OAuth token. The API must derive `VIC` from verified identity and server-side authorization, then establish the database restriction safely.
3. **The API must protect every entry path.** If it relies only on Cedar, a direct or alternative invocation path that bypasses that Gateway decision could bypass the intended checks unless additional controls close those paths.
4. **Endpoint, field and row checks are different.** Permission to call a diagnostics tool is not itself permission to see every endpoint, state or field returned by its backend.

**Could a Cedar-first, service-identity architecture work?** Yes, if the API is deliberately built to trust a securely conveyed, tamper-resistant user/authorization context from an enforced upstream gateway, and no unchecked bypass path exists. That is a **different trust model**. Our chosen OBO flow instead lets the Network Operations API validate its own user-delegated token and calculate James's permissions independently; Cedar can remain an additional tool-level check.

### Example: James requests router R123

1. James's Network Operations API token is validated and identifies his delegated user identity.
2. The API confirms he can invoke **02 Diagnostics**.
3. The API determines that James is allowed to access **VIC** asset records.
4. The database query runs with a trusted VIC restriction; **PostgreSQL RLS excludes records outside VIC**.
5. The API returns permitted diagnostic fields only. A non-VIC asset or an unapproved endpoint is rejected.

An OBO token preserves the delegated identity but **does not grant new entitlements**. Endpoint and state permissions still need explicit enforcement.

## Denied-case tests

| Test | Expected outcome |
|---|---|
| Sarah calls 02 for an authorized asset in any state | Allowed |
| James calls 02 for a VIC asset | Allowed |
| James calls 02 for a NSW asset | Denied; no NSW asset data returned |
| James calls 04 | Denied |
| Emma calls 01 | Allowed; basic status fields only |
| Emma calls 02 or 03 | Denied |
| David or Oliver calls any Network Operations API endpoint | Denied |
| Either service account calls 04 with its authorized application identity | Allowed |
| Either service account calls 01, 02 or 03 | Denied |
| Missing, expired or wrong-audience Network API token | Denied before business processing |
| Caller supplies a forged state header or alters the requested state | Cannot override the verified server-side authorization context |

## Implementation checklist

- Configure token validation for the Network Operations API's **issuer, audience and required permissions**.
- Maintain one clear endpoint/field/state entitlement mapping for users and service accounts.
- Distinguish **delegated human tokens** from **application-only service account tokens**.
- Restrict database access to the API workload; set and clear trusted RLS context safely for each request/transaction.
- Test allowed and denied cases at the **API boundary** and **database boundary**, including cross-state access.
- Log decisions without exposing access tokens or sensitive asset records.

This is the **access contract for the example solution**, not a claim that every control has already been deployment-tested.

For the broader identity architecture, see [Identity and authorization deep dive](identity-and-authorization-deep-dive.md). For the five authentication patterns, see the [main README](../README.md#3-five-access-patterns-for-connected-systems).
