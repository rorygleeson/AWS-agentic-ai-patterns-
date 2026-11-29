# Access Patterns Deep Dive

[← Back to the main README](../../README.md#3-five-access-patterns-for-connected-systems)

This page brings together the **five authentication and authorization patterns** used in our example AgentCore solution. It is a high-level guide to the purpose of each pattern, its identity model and the selected example. More detailed flows and implementation notes can be added here later.

The **three invocation methods** explain how callers reach AgentCore. The **five patterns** below explain what identity the downstream system expects and how access is authorized. These are representative solution choices, not an exhaustive catalogue of all valid approaches.

Each pattern follows the same outline: **Overview → End-to-end flow → Authentication and authorization → Implementation → Tests and evidence**. Pattern 2 already includes an example flow; the other diagrams and technical sections are placeholders for the next pass.

## Pattern 1 — End-user identity not required: AWS IAM Role

### Overview

- **Identity used downstream:** The agent's authorized AWS IAM workload role.
- **Example:** All five human users can retrieve the same approved troubleshooting documents from Shared Knowledge (RAG).
- **Why:** The knowledge is shared, so the downstream service does not require a distinct human OAuth token or OBO exchange.
- **Important distinction:** RAG is the use case; the pattern is IAM workload-identity access.


### End-to-end flow

*Placeholder — add a labelled flow diagram showing the caller, AgentCore Runtime (if used), Gateway, MCP tool, downstream system and relevant trust boundaries.*

### Authentication and authorization

*Placeholder — document the identity used at each boundary, access checks and why this pattern is appropriate.*

### Implementation

*Placeholder — configuration steps, IAM roles or OAuth registrations, tools/targets and example requests.*

### Tests and evidence

*Placeholder — permitted and denied scenarios, expected results and evidence to capture.*

## Pattern 2 — End-user identity required: OAuth 2.0 OBO

### Overview

- **Identity used downstream:** A delegated OAuth access token representing the signed-in user, issued for the receiving API.
- **Example:** James asks for router diagnostics; Network Operations API recognizes him and restricts results to VIC. Sarah has national access, while Emma cannot invoke diagnostics.
- **Why:** The API makes user-specific endpoint, state and field authorization decisions. OBO preserves user identity across token-audience boundaries.
- **Additional controls:** Cedar may authorize the tool at G1; the API authorizes data independently and supplies trusted state context for PostgreSQL RLS. Cedar alone does not automatically convey the verified user to the API.
- **Why exchange tokens if OBO preserves identity?** OBO does more than carry James's identity. Each protected resource must receive a valid **access token issued for that resource's audience**. A token intended for AgentCore Runtime is not automatically valid for Gateway or the Network Operations API. The exchange produces a new audience-specific token that still represents James, instead of treating a Runtime token as a reusable credential everywhere.
- **Why two exchanges in this design?** There are three separately protected resources: **Runtime → Gateway G1 → Network Operations API**. Exchange 1 provides a G1-audience token for the tool invocation; exchange 2 provides a Network Operations API-audience delegated token for the REST request. James signs in once, and the API can independently validate his identity and authorized scopes.
- **Why not just one exchange?** Other architectures can use one. Here, G1 must authenticate the MCP call, while its OpenAPI target must separately authenticate to the final OAuth-protected API. Using application-only credentials for the final call would hide James's verified identity from the API unless a different trusted identity-propagation mechanism were added.
- **Do these tokens grant access to VIC records?** No. A correctly issued access token proves identity and can carry delegated scopes; the API still checks James's endpoint, region and field entitlements and supplies a trusted VIC restriction to PostgreSQL RLS.
- **Further detail:** [Architecture Q&A — why two OBO exchanges?](../architecture-qa.md#why-two-obo-exchanges) and [Network Operations API access appendix](../network-api-access-appendix.md).

### End-to-end flow — James's OBO example

James signs in to the **Enterprise AI Application** through Microsoft Entra ID and asks, “What's wrong with router R123 in Melbourne?” The application invokes **AgentCore Runtime**, where the agent selects the diagnostics MCP tool exposed through **Gateway G1**. The **Network Operations API** must independently recognize James to enforce his endpoint and VIC-only entitlements.

![James's sign-in, Runtime access token, two OBO exchanges, Gateway authorization and Network Operations API response](../diagrams/james-high-level-obo-flow-v3.svg)

**Following the tokens:** At sign-in, the application receives an **ID token** for its login session and a separate **Runtime-audience access token** for calling Runtime. It sends the access token, not the ID token, to Runtime. In this solution, **OBO #1** obtains a **G1-audience access token** for invoking the MCP tool; **OBO #2** obtains a **Network Operations API-audience token** for the final REST request. These tokens represent James but are issued for different protected resources. Each receiving service validates its own token.

**Enforcing the VIC restriction:** Cedar can check whether James may invoke the tool, but the Network Operations API independently verifies James, determines his permitted state from server-side entitlements and supplies a trusted VIC context to **PostgreSQL RLS**. PostgreSQL does not receive or validate James's OAuth token.

[Detailed two-OBO rationale and alternatives](../architecture-qa.md#why-two-obo-exchanges) · [Enterprise AI Application sign-in](../enterprise-ai-application-authentication.md).


### End-to-end flow

*Placeholder — add a labelled flow diagram showing the caller, AgentCore Runtime (if used), Gateway, MCP tool, downstream system and relevant trust boundaries.*

### Authentication and authorization

*Placeholder — document the identity used at each boundary, access checks and why this pattern is appropriate.*

### Implementation

*Placeholder — configuration steps, IAM roles or OAuth registrations, tools/targets and example requests.*

### Tests and evidence

*Placeholder — permitted and denied scenarios, expected results and evidence to capture.*


### Authentication and authorization

The overview and James flow above describe the two audience-specific OBO exchanges and the independent API/RLS checks. *Expand into a boundary-by-boundary table during the detailed pass.*

### Implementation

*Placeholder — Entra app registrations, AgentCore Gateway target configuration, token exchange and API validation.*

### Tests and evidence

*Placeholder — James VIC permitted, non-VIC denied; Sarah national access; Emma diagnostics denied; invalid token audience denied.*

## Pattern 3 — Service Account (M2M) using OAuth 2.0 Client Credentials

### Overview

- **Identity used downstream:** An application-only OAuth token representing the authorized service account rather than a person.
- **Example:** The Entra Service Account invokes an agent for health analysis; the AWS Service Account invokes the health-summary tool directly. Both ultimately access only Network Operations API endpoint 04.
- **Why:** No person is signing in or being impersonated, so OBO is not appropriate. The Network Operations API grants only the authorized application permission.
- **Important distinction:** Using IAM/SigV4 to reach Gateway does not itself grant access to the OAuth-protected backend API.


### End-to-end flow

*Placeholder — add a labelled flow diagram showing the caller, AgentCore Runtime (if used), Gateway, MCP tool, downstream system and relevant trust boundaries.*

### Authentication and authorization

*Placeholder — document the identity used at each boundary, access checks and why this pattern is appropriate.*

### Implementation

*Placeholder — configuration steps, IAM roles or OAuth registrations, tools/targets and example requests.*

### Tests and evidence

*Placeholder — permitted and denied scenarios, expected results and evidence to capture.*

## Pattern 4 — Separate OAuth authorization at an external vendor

### Overview

- **Identity used downstream:** A token issued by the external vendor for its own user account.
- **Example:** David, an internal Network Monitoring Analyst, separately authorizes his NetworkMonitor vendor account to retrieve permitted alerts.
- **Why:** Corporate Entra sign-in does not automatically authorize access to a separate vendor's data.
- **Important distinction:** The vendor issues its own token; this is not our Network Operations API OBO flow.


### End-to-end flow

*Placeholder — add a labelled flow diagram showing the caller, AgentCore Runtime (if used), Gateway, MCP tool, downstream system and relevant trust boundaries.*

### Authentication and authorization

*Placeholder — document the identity used at each boundary, access checks and why this pattern is appropriate.*

### Implementation

*Placeholder — configuration steps, IAM roles or OAuth registrations, tools/targets and example requests.*

### Tests and evidence

*Placeholder — permitted and denied scenarios, expected results and evidence to capture.*

## Pattern 5 — Service Account using AWS IAM Role (SigV4)

### Overview

- **Identity used downstream:** Gateway's AWS IAM role, used to sign the backend API request with SigV4.
- **Example:** Oliver asks for Platform Health information. Cedar at G1 checks his tool permission, and Gateway invokes the IAM-protected Platform Health API.
- **Why:** Not all APIs support OAuth. This **legacy Platform Health API** accepts IAM/SigV4 instead. Its signature identifies Gateway's IAM role, not Oliver.
- **Important distinction:** Because the API **cannot identify Oliver** from Gateway's shared IAM role, **Cedar at G1 must enforce Oliver's tool permission in this design** before the signed request is sent. An alternative trusted upstream authorization mechanism could be designed, but one is essential.
- **Contrast with Pattern 1:** Pattern 1 has no user-specific restrictions for the shared knowledge. Pattern 5 restricts which human may invoke the IAM-backed tool, even though both use an IAM role downstream.

### End-to-end flow

*Placeholder — add a labelled flow diagram showing the caller, AgentCore Runtime (if used), Gateway, MCP tool, downstream system and relevant trust boundaries.*

### Authentication and authorization

*Placeholder — document the identity used at each boundary, access checks and why this pattern is appropriate.*

### Implementation

*Placeholder — configuration steps, IAM roles or OAuth registrations, tools/targets and example requests.*

### Tests and evidence

*Placeholder — permitted and denied scenarios, expected results and evidence to capture.*

---

[Return to the five patterns in the README](../../README.md#3-five-access-patterns-for-connected-systems)
