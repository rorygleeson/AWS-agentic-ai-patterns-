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

In our design, **G1** supports JWT-authenticated access, while **G2** supports AWS IAM/SigV4 access. An AI agent is optional when a caller already knows which MCP tool to invoke.

## Invocation methods

An **invocation method** is the path by which a human or service account reaches AgentCore. These are distinct from the five **access patterns**, which address how the *final connected system* authenticates and authorizes each request.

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
