# Access Patterns Deep Dive

[← Back to the main README](../../README.md#3-five-access-patterns-for-connected-systems)

This page brings together the **five authentication and authorization patterns** used in our example AgentCore solution. It is a high-level guide to the purpose of each pattern, its identity model and the selected example. More detailed flows and implementation notes can be added here later.

The **three invocation methods** explain how callers reach AgentCore. The **five patterns** below explain what identity the downstream system expects and how access is authorized. These are representative solution choices, not an exhaustive catalogue of all valid approaches.

## Pattern 1 — End-user identity not required: AWS IAM Role

- **Identity used downstream:** The agent's authorized AWS IAM workload role.
- **Example:** All five human users can retrieve the same approved troubleshooting documents from Shared Knowledge (RAG).
- **Why:** The knowledge is shared, so the downstream service does not require a distinct human OAuth token or OBO exchange.
- **Important distinction:** RAG is the use case; the pattern is IAM workload-identity access.

## Pattern 2 — End-user identity required: OAuth 2.0 OBO

- **Identity used downstream:** A delegated OAuth access token representing the signed-in user, issued for the receiving API.
- **Example:** James asks for router diagnostics; Network Operations API recognizes him and restricts results to VIC. Sarah has national access, while Emma cannot invoke diagnostics.
- **Why:** The API makes user-specific endpoint, state and field authorization decisions. OBO preserves user identity across token-audience boundaries.
- **Additional controls:** Cedar may authorize the tool at G1; the API authorizes data independently and supplies trusted state context for PostgreSQL RLS. Cedar alone does not automatically convey the verified user to the API.
- **Reference:** [Network Operations API access appendix](../network-api-access-appendix.md).

## Pattern 3 — Service Account (M2M) using OAuth 2.0 Client Credentials

- **Identity used downstream:** An application-only OAuth token representing the authorized service account rather than a person.
- **Example:** The Entra Service Account invokes an agent for health analysis; the AWS Service Account invokes the health-summary tool directly. Both ultimately access only Network Operations API endpoint 04.
- **Why:** No person is signing in or being impersonated, so OBO is not appropriate. The Network Operations API grants only the authorized application permission.
- **Important distinction:** Using IAM/SigV4 to reach Gateway does not itself grant access to the OAuth-protected backend API.

## Pattern 4 — Separate OAuth authorization at an external vendor

- **Identity used downstream:** A token issued by the external vendor for its own user account.
- **Example:** David, an internal Network Monitoring Analyst, separately authorizes his NetworkMonitor vendor account to retrieve permitted alerts.
- **Why:** Corporate Entra sign-in does not automatically authorize access to a separate vendor's data.
- **Important distinction:** The vendor issues its own token; this is not our Network Operations API OBO flow.

## Pattern 5 — Service Account using AWS IAM Role (SigV4)

- **Identity used downstream:** Gateway's AWS IAM role, used to sign the backend API request with SigV4.
- **Example:** Oliver asks for Platform Health information. Cedar at G1 checks his tool permission, and Gateway invokes the IAM-protected Platform Health API.
- **Why:** Not all APIs support OAuth. This **legacy Platform Health API** accepts IAM/SigV4 instead. Its signature identifies Gateway's IAM role, not Oliver.
- **Important distinction:** Because the API **cannot identify Oliver** from Gateway's shared IAM role, **Cedar at G1 must enforce Oliver's tool permission in this design** before the signed request is sent. An alternative trusted upstream authorization mechanism could be designed, but one is essential.
- **Contrast with Pattern 1:** Pattern 1 has no user-specific restrictions for the shared knowledge. Pattern 5 restricts which human may invoke the IAM-backed tool, even though both use an IAM role downstream.

---

[Return to the five patterns in the README](../../README.md#3-five-access-patterns-for-connected-systems)
