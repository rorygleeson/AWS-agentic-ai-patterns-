# Amazon Bedrock AgentCore — deep dive

[← Back to the main README](../README.md#3-five-access-patterns-for-connected-systems)

This page explains the **AgentCore platform components** used in our solution and how callers reach them. The main README focuses on the five **downstream authentication and authorization patterns**; this page covers the platform mechanics that support those patterns.

## AgentCore components at a glance

| Component | Role in our solution |
|---|---|
| **AgentCore Runtime** | Runs the AI agent when the caller needs reasoning, natural-language responses or tool selection. |
| **AgentCore Gateway** | Exposes connected tools using MCP and controls inbound tool access. Callers can use it through an agent or invoke its tools directly. |
| **MCP tools** | Named operations (for example, retrieve a health summary or run diagnostics) exposed by Gateway and mapped to downstream services. |
| **Downstream systems** | The APIs and knowledge bases our agents access through **AgentCore Gateway targets**. These systems enforce their own authentication and permissions; Gateway access alone does not grant backend access. |

In our PoC, **G1** uses OAuth 2.0 access tokens and **G2** uses AWS IAM/SigV4. These are two authentication choices selected for our examples, not the only possible AgentCore configurations.

## How our AgentCore solution connects callers to downstream systems

Our five patterns are driven by **what the downstream system needs to trust**. In AgentCore, three parts of the connection explain how each use case works:

| Design choice | Question it answers | Example from our PoC |
|---|---|---|
| **Invocation method** | Does the caller use an AI agent through Runtime, or invoke a known MCP tool directly? | Entra Service Account uses AI; AWS Service Account invokes the health-summary tool directly. |
| **Gateway inbound authentication** | How does the caller authenticate when invoking tools? | Each Gateway configuration supports **one inbound authentication method**. Human users and the Entra Service Account both use OAuth 2.0, so they share **G1**. The AWS Service Account uses IAM/SigV4, which requires a separate **G2**. |
| **Gateway target type and outbound authentication** | How is the MCP tool connected to the backend, and how does Gateway authenticate to it? | Network Operations API needs OAuth; the legacy Platform Health API accepts IAM/SigV4 only. |

These decisions **support** the five access patterns; they are not five new patterns. In particular, **using AI does not itself require OAuth**, and **calling an MCP tool directly does not itself require IAM**.

## Invocation methods

An **invocation method** is the path by which a human or service account reaches AgentCore. These are distinct from the five **access patterns**, which address how the *final connected system* authenticates and authorizes each request.

### Method 1 — Human uses an AI agent

**Route:** Signed-in person → Enterprise AI Application → AgentCore Runtime → AgentCore Gateway G1 → MCP tool → downstream system.

- **Caller:** Any of the five human users, authenticated through Microsoft Entra ID in the Enterprise AI Application.
- **Why Runtime:** The person asks a natural-language question, so the AI agent chooses and invokes the relevant tool.
- **Inbound credentials:** A token intended for AgentCore Runtime; Gateway G1 receives a separate token for its own audience when needed.
- **Example:** James asks for VIC router diagnostics.
- **Downstream authorization:** Reaching the tool is not sufficient. For the Network Operations API, the API receives a suitable delegated token identifying James and enforces his permitted endpoints and VIC-only records, backed by PostgreSQL RLS (Pattern 2).

### Method 2 — Service account uses an AI agent

**Route:** Entra Service Account (M2M) → AgentCore Runtime → AgentCore Gateway G1 → MCP tool → downstream system.

- **Caller:** An automated service account, not a signed-in person.
- **Why Runtime:** The workflow needs AI to analyse a health summary, so it invokes the agent.
- **Inbound credentials:** Application identity and access tokens, rather than a human delegated identity. Tokens are audience-specific at each protected boundary.
- **Example:** An overnight job asks the agent to analyse network health.
- **Downstream authorization:** The Network Operations API requires an **application-only OAuth 2.0 client-credentials token** and permits endpoint 04 only (Pattern 3). The service account must never be treated as an impersonated user.

### Method 3 — Service account invokes an MCP tool directly

**Route:** AWS Service Account (using IAM Role, M2M) → AgentCore Gateway G2 → MCP tool → downstream system.

- **Caller:** An automated AWS workload using an IAM role.
- **Why no Runtime:** The workflow already knows which tool to call and needs no AI reasoning. It uses MCP to invoke that tool directly, bypassing the agent.
- **Inbound credentials:** AWS IAM/SigV4 authentication at G2. The separate G2 Gateway accommodates the IAM-authenticated invocation route.
- **Example:** A scheduled Lambda retrieves the network health summary.
- **Downstream authorization:** The IAM role allows access to the Gateway but does **not** itself authorize the OAuth-protected Network Operations API. The tool integration obtains an **application-only OAuth 2.0 client-credentials token** for that API, limited to endpoint 04 (Pattern 3).

### Comparison

| | Human → agent | M2M → agent | M2M → tool directly |
|---|---|---|---|
| Caller | Signed-in person | Entra Service Account | AWS Service Account (IAM Role) |
| AI agent used? | Yes | Yes | **No** |
| AgentCore Runtime? | Yes | Yes | **Bypassed** |
| MCP tool entry | G1 | G1 | G2 |
| Inbound authentication | Entra user JWT | Entra application JWT | AWS IAM/SigV4 |
| Example | James diagnoses a router | AI analyses health summary | Scheduled tool fetch |

**Important:** The invocation route does not automatically grant permission to the connected API. Tool access and downstream API authorization are separate checks. See the [Network Operations API access appendix](network-api-access-appendix.md) for endpoint, field and state restrictions.

## Gateway inbound authentication

**Inbound authentication** answers: **Who is allowed to call an MCP tool through AgentCore Gateway?** In our PoC, **G1 accepts OAuth 2.0** and **G2 accepts AWS IAM/SigV4**.

This is separate from **outbound authentication**, which answers: **How does Gateway authenticate when calling the backend API behind the tool?** We explain the outbound methods in the next section.

### Why we use two Gateway configurations

Our selected invocation methods include callers that authenticate to MCP tools using **OAuth 2.0** and callers that use **AWS IAM/SigV4**. An AgentCore Gateway has one inbound authorization configuration, so this PoC uses **G1** for the OAuth 2.0 path and **G2** for the IAM/SigV4 path.

This is a different decision from whether the caller needs AI: **Runtime** is used for agent reasoning and tool selection; a caller that already knows the MCP tool can invoke Gateway directly. Both routes still require the downstream service's own authorization.


## Gateway target types and outbound authentication

This section focuses on **outbound authentication**: how Gateway authenticates when calling the **downstream system** behind an MCP tool. This is separate from the inbound Gateway check described above.

**OAuth 2.0 is used by both humans and service accounts.** The important distinction is **which OAuth flow is being used, and at which boundary**. The three methods below describe how **AgentCore Gateway accesses downstream systems** — not how users initially sign in to our Enterprise AI Application.

- **OAuth Client Credentials (M2M) — application acting as itself:** No human signs in for this request. The application obtains an access token using its **own identity**. **Our example:** the Entra Service Account accesses the Network Operations API health summary.
- **OAuth Authorization Code — a person grants access to third-party data:** David has alerts stored with **NetworkMonitor**, an external vendor. He signs in to NetworkMonitor and **authorises our application to access his alerts**. NetworkMonitor first returns a **short-lived authorization code**. The application exchanges that code at NetworkMonitor's token endpoint for an **access token**, which is then used to call the vendor API. The authorization code is not the token used to retrieve the alerts. **This is OAuth authorization:** David is granting our application permission to access his data held by a third party. It is separate from David signing in to our Enterprise AI Application.
- **OAuth Token Exchange (OBO) — application acts on behalf of a signed-in person:** Gateway obtains a new access token for the downstream API **that still represents the person**. **Our example:** James's Network Operations API token allows the API to enforce his VIC-only permissions.

**In short:** Client Credentials = **application acts as itself**; Authorization Code = **person authorises our application to access their third-party data**; OBO = **carry an authenticated person's identity to another API**.

**Why does the target type matter?** AgentCore Gateway can connect tools to different types of backend. Not every type supports the same outbound OAuth methods.

| Gateway target type | Which of these outbound OAuth methods does it support? |
|---|---|
| [OpenAPI schema target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html) | **All three:** M2M, Authorization Code, OBO |
| [MCP servers target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-MCPservers.html) | **All three:** M2M, Authorization Code, OBO |
| [Amazon API Gateway REST API stage target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-api-gateway.html) | None of these three |
| [AWS Lambda function target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-add-target-lambda.html) | None of these three |
| [Amazon Bedrock Managed Knowledge Bases connector target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-managed-kb.html) | None of these three — uses AWS IAM |

**“None” does not mean no security.** It means the target does not support these **three Gateway-managed outbound OAuth flows**; other authentication methods may apply. Likewise, **“all three” means available options**, not that a target uses all three at once.

These are five target types relevant to our PoC, not an exhaustive AWS list. Each name links to AWS documentation. The next table uses the **same names** to show our choice for each use case.

### How target choice affects our use cases

| Use case | Downstream authentication requirement | Target approach for this PoC | Why it matters |
|---|---|---|---|
| **Shared Knowledge (RAG)** | AWS IAM role; no individual user token | **Amazon Bedrock Managed Knowledge Bases connector target** | Gateway directly exposes Knowledge Base retrieval as an MCP tool using IAM-based outbound access; no custom Lambda or OAuth is required. |
| **James's Network Operations diagnostics** | Delegated OAuth OBO token identifying James | **OpenAPI schema target** | Supports Gateway-managed token exchange; an Amazon API Gateway REST API stage target does not. |
| **Entra Service Account health-summary analysis** | OAuth Client Credentials for Network Operations API endpoint 04 | **OpenAPI schema target** | Gateway needs an application token for the backend even when the caller is a service account. The direct AWS Service Account route also needs this backend authentication. |
| **David's third-party NetworkMonitor alerts** | Vendor OAuth Authorization Code and consent | **OpenAPI schema target** | Supports a separately authorized vendor account. |
| **Oliver's legacy Platform Health API** | IAM/SigV4; the API cannot identify Oliver | **OpenAPI schema target** (proposed; IAM/SigV4 outbound) | Gateway signs the backend request; a separate upstream user-level check restricts Oliver's tool access. |

These are our **current target-type choices for the PoC**; implementation details, permissions and token flows will be validated in the relevant access-pattern deep dives. For Shared Knowledge, the selected target is the native **Amazon Bedrock Managed Knowledge Bases connector target**, which uses IAM-based outbound authentication.

For the reasoning behind OpenAPI schema targets and the alternatives, see the **AgentCore Q&A** below. For the decision to use **two OBO exchanges** in James's request, see the [Architecture Q&A](architecture-qa.md#why-two-obo-exchanges).

## AgentCore Q&A

### Is an MCP tool the same as the backend API?

**No.** For example, `get_diagnostics` is an MCP tool exposed by **AgentCore Gateway G1**. Its **OpenAPI schema target** maps that tool to an existing REST operation such as `GET /assets/{id}/diagnostics`. The Gateway target is integration configuration, **not another backend API**. Gateway checks access to the tool; the Network Operations API separately checks access to its REST endpoint.


### Why are we proposing OpenAPI schema targets for several use cases?

Our Network Operations and NetworkMonitor integrations are **REST APIs**. An OpenAPI schema can describe their operations, and AgentCore Gateway can expose those operations as MCP tools to an AI agent or direct tool caller. We can reuse an existing REST API rather than building and operating a separate MCP server just to expose it.

For James, the Entra Service Account and David, another key reason is that OpenAPI schema targets support the relevant **outbound OAuth** flows: token exchange (OBO), Client Credentials and Authorization Code, respectively.

### Does using an OpenAPI schema target mean the backend must be an MCP server?

**No.** The backend remains a REST API. AgentCore Gateway exposes MCP tools to callers and translates tool requests into API requests. An **MCP servers target** is a separate option for connecting an existing MCP server.

### Can we use an existing Amazon API Gateway API that already supports OAuth, even if it has no OpenAPI specification?

**Yes. We do not need to rebuild the API.** The key distinction is between **what the existing API accepts** and **how AgentCore Gateway authenticates when calling it**.

For example, our **Network Operations API** may already be protected by Microsoft Entra ID OAuth. We have two ways to expose its operations as MCP tools:

- **Native Amazon API Gateway REST API stage target:** Connects to the existing API stage, but this AgentCore target type does **not** offer Gateway-managed outbound OAuth. It supports IAM/SigV4, API keys or no outbound authentication instead.
- **OpenAPI schema target:** Also connects to the **same existing REST API**, but lets AgentCore Gateway manage supported outbound OAuth flows such as James's OBO token exchange.

If the API has no OpenAPI specification, we can **create or export one** that describes its existing endpoints. An OpenAPI specification is a description of the API; it does **not** replace or rebuild the API, its Lambda backend or its Entra ID configuration.

**Bottom line:** An AWS API Gateway API *can* support OAuth. The limitation applies to the **native API Gateway target type inside AgentCore Gateway**, not to Amazon API Gateway itself. That is why our PoC uses an **OpenAPI schema target** when we need Gateway-managed outbound OAuth.

AWS references: [Native API Gateway target — outbound authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-api-gateway.html#supported-outbound-authorization-methods-for-an-api-gateway-api) · [OpenAPI schema target](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html).

### Is OpenAPI always the best target type?

**No.** If we already have an MCP server, an **MCP servers target** may be appropriate and also supports these outbound OAuth flows. Our Shared Knowledge use case uses the native **Amazon Bedrock Managed Knowledge Bases connector target**, which exposes retrieval tools without custom Lambda code and uses IAM-based outbound access. Oliver's IAM/SigV4-only API has different requirements; OAuth support alone does not determine target choice.

AWS references: [Gateway target types](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-targets-mcp.html) · [Outbound authorization options](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html) · [OpenAPI schema targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html).

### Can AgentCore Gateway be accessed privately without inbound authentication?

**Q: Does AgentCore Gateway have to use OAuth/JWT or IAM authentication?**  
**A: No.** AgentCore Gateway supports inbound authorizer type `NONE`, which performs **no authentication or authorization at the Gateway boundary**. This is supported by AWS, but **not selected for our enterprise PoC**: our design retains **G1 = Entra JWT** and **G2 = IAM/SigV4**, with Cedar tool authorization where appropriate.

**Q: Could a `NONE` Gateway still be limited to approved VPCs?**  
**A: Yes.** AWS PrivateLink provides an **interface VPC endpoint** for AgentCore Gateway. An **AWS Organizations Resource Control Policy (RCP)** can deny `bedrock-agentcore:InvokeGateway` when `aws:SourceVpc` or `aws:SourceVpce` is not approved. AWS explicitly says these RCPs apply to **all Gateway inbound types, including `NONE`**. The RCP is attached at the organization root, OU or account—not directly to the Gateway—and **sets a deny perimeter; it never grants access**. A resource-based policy can also be attached to an individual supported AgentCore resource. A VPC endpoint policy and endpoint security groups add further restrictions.

**Q: Does an approved VPC make an unauthenticated Gateway secure for sensitive tools?**  
**A: Not by itself.** A VPC restriction answers **“Where did this request come from?”**, not **“Who is calling?”** With `NONE`, a workload that can reach Gateway through an approved VPC endpoint may invoke its tools unless an additional trusted control blocks it. Sensitive tools therefore need suitable downstream authorization and/or an authentication/interceptor layer.

**Important implementation consideration:** A strict VPC-only RCP will also block an AgentCore Runtime agent that invokes Gateway **outside the approved VPC path**. Runtime must be configured to reach Gateway through an approved interface VPC endpoint, or the perimeter design must explicitly account for that route. Test AWS-service/forward-access-session exceptions and CloudTrail data-event visibility before enforcing an RCP broadly.

**Decision for this PoC:** Recognise **PrivateLink + RCP network restriction** as an optional additional enterprise control. Recognise **`NONE` + restricted network access** as a technically supported alternative, **not** a sixth access pattern and **not** a replacement for G1/G2 authentication in our chosen design.

**AWS references:**
- [Gateway inbound authorization, including `NONE` and its security considerations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-inbound-auth.html)
- [Resource control policies for AgentCore — VPC restriction and `NONE` applicability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-control-policies.html)
- [AgentCore PrivateLink interface VPC endpoints and endpoint policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-interface-endpoints.html)
- [AgentCore resource-based policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html)

## Where to go next

For **how to implement the authentication and authorization**, continue with the individual access-pattern deep dives:

1. [Pattern 1 — Shared Knowledge using AWS IAM](access-patterns/README.md#pattern-1--end-user-identity-not-required-aws-iam-role)
2. [Pattern 2 — James's delegated access (OBO)](access-patterns/README.md#pattern-2--end-user-identity-required-oauth-20-obo)
3. [Pattern 3 — Service-account access (M2M)](access-patterns/README.md#pattern-3--service-account-m2m-using-oauth-20-client-credentials)
4. [Pattern 4 — David's vendor authorization](access-patterns/README.md#pattern-4--separate-oauth-authorization-at-an-external-vendor)
5. [Pattern 5 — Oliver's IAM-only API and Cedar authorization](access-patterns/README.md#pattern-5--iam-only-legacy-api-with-upstream-user-authorization)

For broader design alternatives and the **reason for two OBO exchanges**, see the [Architecture Q&A](architecture-qa.md). For exact endpoint, region and field permissions, see the [Network Operations API access appendix](network-api-access-appendix.md).

[← Return to the main README](../README.md)
