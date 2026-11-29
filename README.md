# AWS AgentCore Authentication & Authorization Patterns

Agentic AI introduces a difficult enterprise architecture challenge: **an agent may need to access several systems, but each system can authenticate callers differently and enforce different permissions**. Preserving a person's identity, allowing a service account to act independently, and obtaining third-party consent are not the same problem.

**The objective of this project is to identify, explain and standardise these common authentication and authorization approaches into reusable AgentCore architecture patterns.** We use one fictional enterprise application, four end systems and seven callers to show when each pattern applies—and how to prevent unauthorized access.

![High-level AgentCore overview: five human users, two service accounts, Enterprise AI Application, AgentCore and four downstream systems](docs/diagrams/agentcore-access-overview-clean-v9.svg)

*At a glance: five human users and two service accounts reach four downstream systems through different AgentCore paths. Exact caller permissions appear in Section 2; the detailed AWS architecture appears in Section 4.*

**Why do we need different access patterns?** Because the end systems trust **different identities**: some need the signed-in person, some need a service account, some require separate authorization from an external provider, and some accept an AWS IAM role. One token or service account cannot safely satisfy all of those requirements.

**How to read this guide:** Meet the **four end systems**, then see the **seven callers** and their exact permissions. Explore the **five access patterns** and then the **AWS architecture**, each with a concrete example. Detailed configuration and technical explanations are linked in the [deep dives](docs/README.md).

**Key distinction:** Three **invocation methods** describe how people or service accounts reach AgentCore; five **access patterns** describe how downstream systems authorize access. Signing into the Enterprise AI Application **never** grants automatic access to every connected system.

## 1. End systems

These are the **four systems** our AgentCore tools connect to. They have different authentication and authorization requirements, which drive the five access patterns in Section 3.

![Four downstream systems: shared RAG, enterprise Network Operations API, external NetworkMonitor, and internal Platform Health API](docs/diagrams/four-end-systems-consistent.svg)

The **Network Operations API** is one API with four operations: asset status, diagnostics, ticket creation and health summary. Section 2 shows exactly which of these endpoints each authorized caller can access.

## 2. Users and their access

**Five people and two service accounts (M2M)** have different permissions. For **every caller**, the diagram shows all four downstream systems with a green tick for access or red X for no access. Whenever Network Operations API is allowed, the permitted **endpoint number and name appear directly underneath it**, along with restrictions.

**Network Operations API — endpoint key** (one API, four operations):

![Network Operations API endpoint key using exactly the same teal, blue, orange and violet colours as the permissions diagram](docs/diagrams/network-api-endpoint-key.svg)

**Access is caller-specific:** Being allowed to use the Network Operations API does **not** mean access to all four endpoints. Each user or service account can invoke only the numbered operations shown on their card. The API also enforces data restrictions: for example, James is limited to Victoria (VIC), with PostgreSQL row-level security (RLS) helping restrict database records by state.

![Seven caller cards, each with green ticks or red crosses for all four downstream systems and inline numbered Network Operations API endpoint permissions](docs/diagrams/users-service-accounts-v10.svg)

**Why these seven callers?** Each demonstrates a different access decision or invocation route:

| Caller | Why included |
|---|---|
| <img src="docs/diagrams/icons/sarah.svg" width="26" height="26" alt="sarah icon"> **Sarah — National Admin** | Network Operations API access across all states. |
| <img src="docs/diagrams/icons/james.svg" width="26" height="26" alt="james icon"> **James — VIC Engineer** | We include James to demonstrate **row-level security (RLS) and its link to authentication**. He uses the same endpoints as Sarah (**01–03**), but the API must identify him to restrict his records to **VIC**. This is why Pattern 2 preserves his identity using OBO. |
| <img src="docs/diagrams/icons/emma.svg" width="26" height="26" alt="emma icon"> **Emma — Service Desk** | Demonstrates **endpoint-level authorization**: Emma may call **01 Asset status only**, not diagnostics (02), ticket creation (03) or health summary (04). Her status response also contains basic fields only. |
| <img src="docs/diagrams/icons/david.svg" width="26" height="26" alt="david icon"> **David — Network Monitoring Analyst** | David is an internal employee using **NetworkMonitor, a third-party provider (3PP) operated by an external company**. He must authorize his vendor account separately using **the vendor's OAuth**, not our corporate Entra authorization. |
| <img src="docs/diagrams/icons/oliver.svg" width="26" height="26" alt="oliver icon"> **Oliver — Platform Analyst** | Unlike the shared knowledge available to **all five users (as per Pattern 1)**, the **legacy Platform Health API** is restricted to **Oliver only**. It uses AWS IAM rather than individual user logins, so **we must check who is allowed before calling it**. |
| <img src="docs/diagrams/icons/entra-service-account.svg" width="26" height="26" alt="entra-service-account icon"> **Entra Service Account (M2M)** | **Uses AI** to analyse the health summary, so this service account invokes AgentCore Runtime to access the agent; no human signs in. |
| <img src="docs/diagrams/icons/aws-service-account.svg" width="26" height="26" alt="aws-service-account icon"> **AWS Service Account (using IAM Role, M2M)** | **Does not use AI**, so it bypasses the agent and uses **MCP** to invoke the health-summary tool directly through AgentCore Gateway, authenticated with **AWS IAM/SigV4**. |

**Default deny:** Access not explicitly shown is denied. James is restricted to **VIC**, Emma can see only basic asset-status fields, and both service accounts can use **health summary (04)** only. A service account runs without a human signing in.

For the four REST paths, caller-by-caller authorization, denied-case tests and PostgreSQL RLS, see the dedicated [**Network Operations API access appendix**](docs/network-api-access-appendix.md).


## 3. Five access patterns for connected systems

Considering our **five human users**, **two service accounts**, and what each can and cannot access, we have identified **five authentication and authorization patterns** for this solution. The **three invocation methods** also shape these choices: they determine how a request reaches AgentCore and whether it represents a person or a service account. Together with each downstream system's identity and data-access requirements, they lead to the five patterns described below.

### Three invocation methods

| Method | Caller and route | Example |
|---|---|---|
| **Human → agent** | Five signed-in people → Enterprise AI Application → Runtime → **G1 (JWT)** | James asks for VIC router diagnostics. |
| **M2M → agent** | **Entra Service Account** → Runtime → **G1 (JWT)** with separate application tokens | Overnight AI analysis of the health summary. |
| **M2M → tool directly** | **AWS Service Account (using IAM Role)** → **G2 (IAM/SigV4)**; no Runtime | Scheduled Lambda fetches the health summary without AI. |

A **service account (M2M)** acts without a signed-in human. Automated application tokens must **never** be used as if they represented a human. An invocation method may use more than one access pattern.


### Pattern 1 — End-user identity not required: AWS IAM Role

**Authentication pattern:** The downstream AWS service authenticates the **agent's IAM workload role**, not the signed-in person's Entra token. No user-specific OAuth/OBO exchange is required at this boundary.

**Example — Shared Knowledge (RAG):** Emma asks, “What's the approved outage procedure?” The agent uses its authorized IAM role to retrieve documents from **Amazon Bedrock Knowledge Bases**. All five signed-in human users can access the same approved knowledge.

**Why this pattern?** The approved knowledge is deliberately **shared** among all five human users. The downstream service authorizes the agent's AWS IAM workload role, so it does not need each person's identity or an OAuth OBO token. **RAG is the example, not the authentication mechanism.**

[Pattern 1 deep dive](docs/access-patterns/README.md#pattern-1--end-user-identity-not-required-aws-iam-role).

### Pattern 2 — End-user identity required: OAuth 2.0 OBO

**Example:** James requests router diagnostics. The Network Operations API receives an appropriately scoped **delegated token identifying James**, and returns only permitted **VIC** records. Sarah can use the same diagnostics endpoint nationally; Emma cannot use it.

**Why this pattern?** The API needs to know **which human** is requesting an operation. Runtime's token cannot simply be replayed at G1 or the API, because each is a different token audience. The two OBO exchanges preserve James's delegated identity across the boundaries; the API enforces endpoint, region and field permissions, backed by PostgreSQL row-level security (RLS). **OBO does not itself grant entitlements.** **Why not Cedar alone?** Cedar can authorize James to invoke the diagnostics tool at G1, but that decision does not automatically give the Network Operations API a verified user identity or trusted state restriction for PostgreSQL RLS. This design uses OBO so the API can independently identify James, enforce his VIC-only entitlement, and supply the trusted RLS context.

[Pattern 2 deep dive](docs/access-patterns/README.md#pattern-2--end-user-identity-required-oauth-20-obo).

### Pattern 3 — Service Account (M2M) using OAuth 2.0 Client Credentials

**Example:** Both service accounts may retrieve **Network Operations API endpoint 04 — health summary**, but no individual assets or diagnostics.

**Why this pattern?** There is **no human to impersonate**, so OBO is inappropriate. The **Entra Service Account** asks the agent to analyse the summary via **Runtime → G1**. The **AWS Service Account (using IAM Role)** invokes the known summary tool directly through **G2** without AI. Each route ultimately obtains a separate **Entra application-only token** for the Network Operations API, which verifies its application identity and **HealthSummary.Read** permission. IAM access to G2 alone does not authorize the OAuth-protected final API.

[Pattern 3 deep dive](docs/access-patterns/README.md#pattern-3--service-account-m2m-using-oauth-20-client-credentials).

### Pattern 4 — Separate OAuth authorization at an external vendor

**Example:** David asks for alerts from **NetworkMonitor**, an independently operated third-party monitoring service. He separately authorizes his vendor account; the agent can then retrieve only his permitted vendor alerts.

**Why this pattern?** Signing in through corporate Entra ID **does not grant access to the vendor's account**. NetworkMonitor issues and validates its own OAuth token (Authorization Code with PKCE in the simulation). This is separate authorization, not Entra OBO to our Network Operations API.

[Pattern 4 deep dive](docs/access-patterns/README.md#pattern-4--separate-oauth-authorization-at-an-external-vendor).

### Pattern 5 — Service Account using AWS IAM Role (SigV4)

**Example:** Oliver asks, “Is our platform healthy?” **Cedar at G1** confirms he may invoke the Platform Health tool. Gateway then calls the **Platform Health API** using its **service identity (AWS IAM role)** and a **SigV4-signed request**. The API authenticates the IAM role, **not Oliver's Entra identity**.

**Why this pattern?** Not every API supports OAuth. Our **legacy Platform Health API** uses **IAM/SigV4**, so it authenticates Gateway's AWS IAM role and **cannot tell which human, such as Oliver, requested the operation** from that signature. Without an upstream user-level check, anyone authorized to use that shared Gateway route could potentially invoke the tool. **Cedar at G1 is the mandatory upstream control in this design**: it checks Oliver's permission before Gateway calls the legacy API. **Unlike Pattern 1**, which deliberately provides the same shared knowledge to all five users, Pattern 5 **requires user-specific tool authorization** before the shared IAM role is used. The native AgentCore API Gateway REST-stage target requires a public **endpoint type**, but API methods remain IAM-protected—it does **not** imply anonymous access.

[Pattern 5 deep dive](docs/access-patterns/README.md#pattern-5--service-account-using-aws-iam-role-sigv4).

*Scope note: These five patterns reflect the authentication and authorization choices in this example solution. They are not an exhaustive list; other valid approaches and combinations are possible depending on the application, identity provider and downstream system.*

<a id="architecture-overview"></a>

## 4. Architecture overview

**Follow James's request:** James signs in to the **Enterprise AI Application** through Microsoft Entra ID and asks, “What's wrong with router R123 in Melbourne?” The application calls the managed **AgentCore Runtime API** using an Entra-issued **Runtime access token**. **AgentCore Runtime** runs the **agent**, which invokes the diagnostics tool through **AgentCore Gateway (G1)**. **We preserve James's identity end to end because the Network Operations API authorizes access by user**: it must know James is calling to allow the diagnostics endpoint but restrict his results to **VIC**. **For our user-specific RLS design, James must first be authenticated.** The API validates his token, determines his permitted state from his verified identity and server-side permissions, then passes a trusted **VIC** context to PostgreSQL **row-level security (RLS)** to filter the asset rows. **PostgreSQL does not authenticate James or receive his OAuth token.**

![James's end-to-end sign-in, Runtime access token, two OBO token exchanges, G1 authorization and Network Operations API response](docs/diagrams/james-high-level-obo-flow-v3.svg)

**What the diagram shows:** During the initial **Authorization Code + PKCE** sign-in, Microsoft Entra ID issues **both tokens together** in this example: an **ID token** for James's application login and a separate **Runtime access token** whose audience is AgentCore Runtime. The application sends the **Runtime access token**, never the ID token, to Runtime. **OBO #1** exchanges it for a **G1 access token**; **OBO #2** exchanges the G1 access token for a **Network Operations API access token**. Both OBO results represent James and are valid only for their intended receiving APIs. Each receiving resource validates its own audience-specific token. **Cedar** can authorize the tool at G1; the API independently checks endpoint and data access. [Why two OBO exchanges, and possible simpler alternatives](docs/architecture-qa.md) · [Application sign-in detail](docs/enterprise-ai-application-authentication.md).

### Why G1 and G2?

Each AgentCore Gateway has one configured inbound authorization method. **G1** accepts correctly audience-scoped Entra JWTs; **G2** accepts IAM/SigV4 requests. We use two gateways to demonstrate both. Each gateway still needs an authorized outbound identity for the target system. The final API independently checks its own permissions. [AgentCore component reference](docs/agentcore-components.md).

### AWS architecture

![Mobile-readable AWS AgentCore architecture showing the human and two service-account paths](docs/diagrams/aws-agentcore-architecture-mobile.svg)

[Open the full-width AWS service-icon architecture](docs/diagrams/aws-agentcore-architecture.svg).

**Component names used throughout:** **AgentCore Runtime** runs the agent; **AgentCore Gateway** publishes approved **MCP tools**; a **Gateway target** configures the connection from a tool to its backend (it is not an additional API); **AgentCore Identity** brokers supported OAuth credentials/token exchanges; **Cedar** expresses Gateway tool-authorization rules. MCP is a tool protocol, **not** an authentication mechanism. Optional **Memory** and **Agent Registry** are explained in the [component deep dive](docs/agentcore-components.md).

### Where authorization is enforced

| Control | Responsibility |
|---|---|
| **Microsoft Entra ID** | Issues the ID and access tokens for their intended audiences. |
| **AgentCore inbound JWT authorizer** | Runtime and G1 validate the incoming JWT and configured claims. |
| **Cedar at G1** | Allows or denies approved MCP tool invocations for the verified principal. |
| **Network Operations API** | Validates its API-audience OAuth token and enforces operation, user/application, region and field entitlements. |
| **PostgreSQL RLS** | Applies trusted row restrictions supplied by the API; PostgreSQL does **not** interpret OAuth tokens. |
| **Platform Health API** | Authenticates Gateway's SigV4/IAM role; it does not know Oliver from that signature. |

**Is Cedar required everywhere?** No. For the Network Operations API, it is **defence in depth** because the final API also knows and authorizes the user. For Oliver's IAM-only Platform Health API, a trusted **upstream human-permission check is essential**; Cedar provides that check in this design. Cedar never replaces token exchanges or downstream data authorization.

**API authorizer precision:** The Network Operations REST API must configure an appropriate API Gateway authorizer and/or Lambda validation for the Entra token, audience and required permission claims. API logic then enforces the endpoint and data entitlements; PostgreSQL RLS enforces database-row restrictions. Do not assume API Gateway REST automatically checks arbitrary Entra scopes without that configuration.

[Identity, Entra groups, app roles, scopes, Cedar and RLS — deep dive](docs/identity-and-authorization-deep-dive.md).

---

## Detailed documentation

- [Five access-pattern deep dives](docs/access-patterns/README.md) — technical explanations and implementation guides.
- [Architecture Q&A](docs/architecture-qa.md) — two-OBO justification, alternatives and trade-offs.
- [Identity and authorization](docs/identity-and-authorization-deep-dive.md) — Entra, Cedar and API authorization.
- [Appendix — Database row-level security (RLS)](docs/identity-and-authorization-deep-dive.md#how-oauth-connects-to-postgresql-rls) — how the Network Operations API enforces database-row restrictions.
- [AgentCore components and application authentication](docs/README.md#architecture).

[Browse all technical documentation](docs/README.md).
