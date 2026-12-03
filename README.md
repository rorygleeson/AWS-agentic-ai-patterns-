# AWS AgentCore Authentication & Authorization Patterns

Agentic AI introduces a difficult enterprise architecture challenge: **an agent may need to access several systems, but each system can authenticate callers differently and enforce different permissions**. Preserving a person's identity, allowing a service account to act independently, and obtaining third-party consent are not the same problem.

**The objective of this project is to identify, explain and standardise these common authentication and authorization approaches into reusable AgentCore architecture patterns.** We use one fictional enterprise application, four downstream systems and seven callers to show when each pattern applies—and how to prevent unauthorized access.

<p align="center">
  <a href="docs/diagrams/agentcore-access-overview-clean-v9.svg"><img src="docs/diagrams/agentcore-access-overview-clean-v9.svg" width="540" alt="High-level AgentCore overview: five human users, two service accounts, Enterprise AI Application, AgentCore and four downstream systems"></a>
</p>

*At a glance: five human users and two service accounts reach four downstream systems through different AgentCore paths. Exact caller permissions appear in Section 2; the detailed AWS architecture appears in Section 4.*

**Why do we need different access patterns?** Because the downstream systems trust **different identities**: some need the signed-in person, some need a service account, some require separate authorization from an external provider, and some accept an AWS IAM role. One token or service account cannot safely satisfy all of those requirements.

**How to read this guide:** Meet the **four downstream systems**, then see the **seven callers** and their exact permissions. Explore the **five access patterns** and then the **AWS architecture**, each with a concrete example. Detailed configuration and technical explanations are linked in the [deep dives](docs/README.md).

**Key distinction:** Three **invocation methods** describe how people or service accounts reach AgentCore; five **access patterns** describe how downstream systems authorize access. Signing into the Enterprise AI Application **never** grants automatic access to every connected system.

## 1. End systems

These are the **four downstream systems** (also called end systems) our AgentCore tools connect to. They have different authentication and authorization requirements, which drive the five access patterns in Section 3.

<p align="center">
  <a href="docs/diagrams/four-end-systems-consistent.svg"><img src="docs/diagrams/four-end-systems-consistent.svg" width="650" alt="Four downstream systems: shared RAG, enterprise Network Operations API, external NetworkMonitor, and internal Platform Health API"></a>
</p>

The **Network Operations API** is one API with four operations: asset status, diagnostics, ticket creation and health summary. Section 2 shows exactly which of these endpoints each authorized caller can access.

## 2. Users and their access

**Five people and two service accounts (M2M)** have different permissions. For **every caller**, the diagram shows all four downstream systems with a green tick for access or red X for no access. Whenever Network Operations API is allowed, the permitted **endpoint number and name appear directly underneath it**, along with restrictions.

**Network Operations API — endpoint key** (one API, four operations):

<p align="center">
  <a href="docs/diagrams/network-api-endpoint-key.svg"><img src="docs/diagrams/network-api-endpoint-key.svg" width="650" alt="Network Operations API endpoint key using exactly the same teal, blue, orange and violet colours as the permissions diagram"></a>
</p>

**Access is caller-specific:** Being allowed to use the Network Operations API does **not** mean access to all four endpoints. Each user or service account can invoke only the numbered operations shown on their card. The API also enforces data restrictions: for example, James is limited to Victoria (VIC), with PostgreSQL row-level security (RLS) helping restrict database records by state.

<p align="center">
  <a href="docs/diagrams/users-service-accounts-v10.svg"><img src="docs/diagrams/users-service-accounts-v10.svg" width="580" alt="Seven caller cards, each with green ticks or red crosses for all four downstream systems and inline numbered Network Operations API endpoint permissions"></a>
</p>

**Why these seven callers?** Each demonstrates a different access decision or invocation route:

| Caller | Why included |
|---|---|
| <img src="docs/diagrams/icons/sarah.svg" width="26" height="26" alt="sarah icon"> **Sarah — National Admin** | Network Operations API access across all states. |
| <img src="docs/diagrams/icons/james.svg" width="26" height="26" alt="james icon"> **James — VIC Engineer** | We include James to demonstrate **row-level security (RLS) and its link to authentication**. He uses the same endpoints as Sarah (**01–03**), but the API must identify him to restrict his records to **VIC**. This is why Pattern 2 preserves his identity using **OAuth 2.0 On-Behalf-Of (OBO)**. |
| <img src="docs/diagrams/icons/emma.svg" width="26" height="26" alt="emma icon"> **Emma — Service Desk** | Demonstrates **endpoint-level authorization**: Emma may call **01 Asset status only**, not diagnostics (02), ticket creation (03) or health summary (04). Her status response also contains basic fields only. |
| <img src="docs/diagrams/icons/david.svg" width="26" height="26" alt="david icon"> **David — Network Monitoring Analyst** | David is an internal employee using **NetworkMonitor, a third-party provider (3PP) operated by an external company**. He must authorize his vendor account separately using **the vendor's OAuth**, not our corporate Entra authorization. |
| <img src="docs/diagrams/icons/oliver.svg" width="26" height="26" alt="oliver icon"> **Oliver — Platform Analyst** | Unlike the shared knowledge available to **all five users (as per Pattern 1)**, the **legacy Platform Health API** is restricted to **Oliver only**. It uses AWS IAM rather than individual user logins, so **we must check who is allowed before calling it**. |
| <img src="docs/diagrams/icons/entra-service-account.svg" width="26" height="26" alt="entra-service-account icon"> **Entra Service Account (M2M)** | **Uses AI** to analyse the health summary, so this service account invokes AgentCore Runtime to access the agent; no human signs in. |
| <img src="docs/diagrams/icons/aws-service-account.svg" width="26" height="26" alt="aws-service-account icon"> **AWS Service Account (using IAM Role, M2M)** | **Does not use AI**, so it bypasses the agent and uses **Model Context Protocol (MCP)** to invoke the health-summary tool directly through AgentCore Gateway, authenticated with **AWS IAM/SigV4**. |

For more detail on **Network Operations API access restrictions**, endpoint permissions and how **PostgreSQL row-level security (RLS)** enforces state-based data access, see the [**Network Operations API access appendix**](docs/network-api-access-appendix.md).


## 3. Five access patterns for connected systems

To use AgentCore, a **human user or service account must first invoke either an AI agent or an MCP tool**. An *invocation method* is simply the way that caller reaches AgentCore. In our solution, there are three **invocation methods**: **human → agent**, **service account → agent**, and **service account → MCP tool directly** (without AI). For more detail on the **AgentCore components and invocation methods**, see the [AgentCore deep dive](docs/agentcore-deep-dive.md).

Taking these invocation methods into account, along with our **five users**, **two service accounts**, and the different authentication and data-access requirements of the downstream systems, we have identified **five access patterns**.

### Pattern 1 — End-user identity not required: AWS IAM Role

**Example — Shared Knowledge (RAG):** Emma asks, “What's the approved outage procedure?” The agent uses its authorized IAM role to retrieve documents from **Amazon Bedrock Knowledge Bases**. All five signed-in human users can access the same approved knowledge.

**Why this pattern?** The approved knowledge is deliberately **shared** among all five human users. The downstream service authenticates the **agent's IAM workload role**, not each person's identity, so no user-specific OAuth OBO exchange is required.

[Pattern 1 deep dive](docs/access-patterns/README.md#pattern-1--end-user-identity-not-required-aws-iam-role).

### Pattern 2 — End-user identity required: OAuth 2.0 OBO

**Example:** James requests router diagnostics. The Network Operations API receives an appropriately scoped **delegated token identifying James**, and returns only permitted **VIC** records. Sarah can use the same diagnostics endpoint nationally; Emma cannot use it.

**Why this pattern?** The API must know **which authenticated person** is making the request so it can enforce that person's endpoint, state and field permissions. OAuth 2.0 **On-Behalf-Of (OBO)** preserves James's identity when obtaining access tokens for downstream services. The API verifies that identity, checks James's **VIC-only** entitlement and supplies trusted context to **PostgreSQL row-level security (RLS)** so the database returns only permitted rows.

[Pattern 2 deep dive](docs/access-patterns/README.md#pattern-2--end-user-identity-required-oauth-20-obo).

### Pattern 3 — Service Account (M2M) using OAuth 2.0 Client Credentials

**Example:** The **Entra Service Account** uses an AI agent to analyse the network health summary. It may retrieve **Network Operations API endpoint 04 — health summary**, but not individual assets or diagnostics.

**Why this pattern?** No human signs in. The service account uses **OAuth 2.0 Client Credentials** to authenticate to the Network Operations API, which verifies the service account's identity and **HealthSummary.Read** permission before returning the summary.

[Pattern 3 deep dive](docs/access-patterns/README.md#pattern-3--service-account-m2m-using-oauth-20-client-credentials).

### Pattern 4 — Separate OAuth authorization at an external vendor

**Example:** David asks for alerts from **NetworkMonitor**, an independently operated third-party monitoring service. He separately authorizes his vendor account; the agent can then retrieve only his permitted vendor alerts.

**Why this pattern?** Signing in through corporate Entra ID **does not grant access to the vendor's account**. NetworkMonitor issues and validates its own OAuth token (Authorization Code with PKCE in the simulation). This is separate authorization, not Entra OBO to our Network Operations API.

[Pattern 4 deep dive](docs/access-patterns/README.md#pattern-4--separate-oauth-authorization-at-an-external-vendor).

### Pattern 5 — IAM-only legacy API with upstream user authorization

**Example:** Oliver asks, “Is our platform healthy?” **Cedar** checks that Oliver is allowed to use the Platform Health tool. The tool calls the **legacy Platform Health API** using an **AWS IAM role and SigV4**, so the API authenticates the service identity rather than Oliver personally.

**Why this pattern?** The legacy Platform Health API **only supports AWS IAM role authentication**. It cannot identify Oliver or enforce permissions for individual users. Since **only Oliver** may use the tool, we need a **separate upstream authorization check**. In our design, Cedar verifies Oliver's permission **before** the API is called. This is what distinguishes Pattern 5 from **Pattern 1**: both use an AWS IAM role downstream, but Pattern 1 gives all five users access to shared knowledge, whereas Pattern 5 needs an **additional user-specific authorization check**.

[Pattern 5 deep dive](docs/access-patterns/README.md#pattern-5--iam-only-legacy-api-with-upstream-user-authorization).

*Scope note: These five patterns reflect the authentication and authorization choices in this example solution. They are not an exhaustive list; other valid approaches and combinations are possible depending on the application, identity provider and downstream system.*

<a id="architecture-overview"></a>

## 4. High-level architecture

The diagram brings together the components used by our five patterns: **Microsoft Entra ID** for identity, the **Enterprise AI Application**, **AgentCore Runtime** for AI agent execution, **AgentCore Gateway** for MCP tool access, and the four downstream systems. Human users enter through the application; service accounts can invoke the agent or an MCP tool directly.

For a high-level introduction to **Amazon Bedrock AgentCore** and its main components, see the [AgentCore deep dive — components at a glance](docs/agentcore-deep-dive.md#agentcore-components-at-a-glance).

<p align="center">
  <a href="docs/diagrams/aws-agentcore-architecture-mobile-v8.svg"><img src="docs/diagrams/aws-agentcore-architecture-mobile-v8.svg" width="560" alt="AWS AgentCore architecture showing the human and service-account paths and downstream systems"></a>
</p>

**Why two service-account paths?** The Entra Service Account needs **AI to analyse** the health summary, so it invokes **AgentCore Runtime** and the agent uses MCP tools through **Gateway G1**. The AWS Service Account **does not need AI** because it already knows which tool to call, so it **bypasses Runtime** and invokes the MCP tool directly through **Gateway G2**.

**Why two Gateway configurations?** Our PoC includes patterns with different authentication requirements. For example, the **Entra Service Account uses OAuth 2.0**, while the **AWS Service Account uses IAM/SigV4**. Because each Gateway accepts one inbound authentication configuration, we use **two Gateways in total: G1 and G2**. **G1 is shown twice in the diagram because it is shared by human users and the Entra Service Account.** See the [AgentCore deep dive](docs/agentcore-deep-dive.md#why-we-use-two-gateway-configurations) for details.

**Security boundaries:** AgentCore validates access to agents and tools. **Cedar** can restrict which users invoke particular tools. Connected APIs still check the identity and permissions appropriate to each system; the Network Operations API also supplies trusted state restrictions to **PostgreSQL RLS**.

For detailed authentication and token flows, see the [five pattern deep dives](docs/access-patterns/README.md).

---

## Detailed documentation

- [Five access-pattern deep dives](docs/access-patterns/README.md) — technical explanations and implementation guides.
- [Architecture Q&A](docs/architecture-qa.md) — two-OBO justification, alternatives and trade-offs.
- [Identity and authorization](docs/identity-and-authorization-deep-dive.md) — Entra, Cedar and API authorization.
- [Appendix — Database row-level security (RLS)](docs/identity-and-authorization-deep-dive.md#how-oauth-connects-to-postgresql-rls) — how the Network Operations API enforces database-row restrictions.
- [AgentCore components and application authentication](docs/README.md#architecture).

[Browse all technical documentation](docs/README.md).
