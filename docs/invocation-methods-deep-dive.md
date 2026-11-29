# Three AgentCore invocation methods — deep dive

[← Back to the five access patterns](../README.md#3-five-access-patterns-for-connected-systems)

An **invocation method** describes how a caller reaches an agent or a tool. It is different from a **downstream access pattern**, which describes how the final system authenticates and authorizes a request. These are separate decisions: the same invocation method can support more than one of the five patterns.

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
