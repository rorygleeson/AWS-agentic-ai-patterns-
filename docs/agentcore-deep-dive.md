# Amazon Bedrock AgentCore — deep dive

[← Back to the main README](../README.md#3-five-access-patterns-for-connected-systems)

This page explains the **AgentCore platform components** used in our solution and how callers reach them. The main README focuses on the five **downstream authentication and authorization patterns**; this page covers the platform mechanics that support those patterns.

## AgentCore components at a glance

| Component | Role in our solution |
|---|---|
| **AgentCore Runtime** | Runs the AI agent when the caller needs reasoning, natural-language responses or tool selection. |
| **AgentCore Gateway** | Exposes connected tools using MCP and controls inbound tool access. Callers can use it through an agent or invoke its tools directly. |
| **MCP tools** | Named operations (for example, retrieve a health summary or run diagnostics) exposed by Gateway and mapped to downstream services. |
| **Downstream systems** | The actual APIs and knowledge base. They enforce their own authentication and permissions; Gateway access alone does not grant backend access. |

In our PoC, **G1** uses OAuth 2.0 access tokens and **G2** uses AWS IAM/SigV4. These are two authentication choices selected for our examples, not the only possible AgentCore configurations.

## Gateway target types and outbound authentication

**Inbound authentication** controls who can call Gateway (G1 uses OAuth 2.0 and G2 uses IAM/SigV4 in our PoC). **Outbound authentication** controls how Gateway calls a particular downstream target. These are separate decisions. Gateway exposes tools to its callers using MCP, but the **target type** determines which outbound authentication options are available.

| Gateway target type | OAuth Client Credentials (M2M) | OAuth Authorization Code (vendor consent) | OAuth token exchange (OBO) |
|---|:---:|:---:|:---:|
| OpenAPI schema target | Yes | Yes | Yes |
| MCP server target | Yes | Yes | Yes |
| Native API Gateway REST-stage target | No | No | No |
| Native Lambda function target | No | No | No |

For our patterns:

- **Pattern 2 — James's user identity and OBO:** Use an **OpenAPI schema target** for the OAuth-protected Network Operations API (or a suitably designed OAuth-capable MCP server target). A native API Gateway REST-stage target does not provide Gateway-managed outbound OAuth token exchange.
- **Pattern 3 — Service-account Client Credentials:** Use an OAuth-capable target for the Network Operations API, even if the service account reaches Gateway using IAM/SigV4. Gateway inbound authentication does not authorize the downstream API.
- **Pattern 4 — External vendor OAuth:** Use an OpenAPI or MCP server target that supports the vendor's Authorization Code flow and required consent.
- **Patterns 1 and 5 — IAM-backed services:** Use an appropriate IAM-authorized integration. They do not require outbound OAuth merely because the agent invokes a tool.

**Important:** An **OpenAPI target is not itself an MCP server**. Gateway translates the OpenAPI-defined operations into MCP tools for its callers. An external MCP server is a different target type, but both can support these OAuth outbound options. The exact target, token-exchange configuration, user-consent lifecycle and applicable AWS limitations must be validated during implementation.

AWS references: [Gateway outbound authorization matrix](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html) · [OpenAPI targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html) · [MCP server targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-MCPservers.html).

## Invocation methods

An **invocation method** is the path by which a human or service account reaches AgentCore. These are distinct from the five **access patterns**, which address how the *final connected system* authenticates and authorizes each request.

## Why we use two Gateway configurations

Our selected invocation methods include callers that authenticate to MCP tools using **OAuth 2.0** and callers that use **AWS IAM/SigV4**. An AgentCore Gateway has one inbound authorization configuration, so this PoC uses **G1** for the OAuth 2.0 path and **G2** for the IAM/SigV4 path.

This is a different decision from whether the caller needs AI: **Runtime** is used for agent reasoning and tool selection; a caller that already knows the MCP tool can invoke Gateway directly. Both routes still require the downstream service's own authorization.

## Method 1 — Human uses an AI agent

**Route:** Signed-in person → Enterprise AI Application → AgentCore Runtime → AgentCore Gateway G1 → MCP tool → downstream system.

- **Caller:** Any of the five human users, authenticated through Microsoft Entra ID in the Enterprise AI Application.
- **Why Runtime:** The person asks a natural-language question, so the AI agent chooses and invokes the relevant tool.
- **Inbound credentials:** A token intended for AgentCore Runtime; Gateway G1 receives a separate token for its own audience when needed.
- **Example:** James asks for VIC router diagnostics.
- **Downstream authorization:** Reaching the tool is not sufficient. For the Network Operations API, the API receives a suitable delegated token identifying James and enforces his permitted endpoints and VIC-only records, backed by PostgreSQL RLS (Pattern 2).

## Method 2 — Service account uses an AI agent

**Route:** Entra Service Account (M2M) → AgentCore Runtime → AgentCore Gateway G1 → MCP tool → downstream system.

- **Caller:** An automated service account, not a signed-in person.
- **Why Runtime:** The workflow needs AI to analyse a health summary, so it invokes the agent.
- **Inbound credentials:** Application identity and access tokens, rather than a human delegated identity. Tokens are audience-specific at each protected boundary.
- **Example:** An overnight job asks the agent to analyse network health.
- **Downstream authorization:** The Network Operations API requires an **application-only OAuth 2.0 client-credentials token** and permits endpoint 04 only (Pattern 3). The service account must never be treated as an impersonated user.

## Method 3 — Service account invokes an MCP tool directly

**Route:** AWS Service Account (using IAM Role, M2M) → AgentCore Gateway G2 → MCP tool → downstream system.

- **Caller:** An automated AWS workload using an IAM role.
- **Why no Runtime:** The workflow already knows which tool to call and needs no AI reasoning. It uses MCP to invoke that tool directly, bypassing the agent.
- **Inbound credentials:** AWS IAM/SigV4 authentication at G2. The separate G2 Gateway accommodates the IAM-authenticated invocation route.
- **Example:** A scheduled Lambda retrieves the network health summary.
- **Downstream authorization:** The IAM role allows access to the Gateway but does **not** itself authorize the OAuth-protected Network Operations API. The tool integration obtains an **application-only OAuth 2.0 client-credentials token** for that API, limited to endpoint 04 (Pattern 3).

## Comparison

| | Human → agent | M2M → agent | M2M → tool directly |
|---|---|---|---|
| Caller | Signed-in person | Entra Service Account | AWS Service Account (IAM Role) |
| AI agent used? | Yes | Yes | **No** |
| AgentCore Runtime? | Yes | Yes | **Bypassed** |
| MCP tool entry | G1 | G1 | G2 |
| Inbound authentication | Entra user JWT | Entra application JWT | AWS IAM/SigV4 |
| Example | James diagnoses a router | AI analyses health summary | Scheduled tool fetch |

**Important:** The invocation route does not automatically grant permission to the connected API. Tool access and downstream API authorization are separate checks. See the [Network Operations API access appendix](network-api-access-appendix.md) for endpoint, field and state restrictions.
