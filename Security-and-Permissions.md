# Security and Permissions

Security is the concern that nearly every pilot and beta customer raises first. They want to know: if I connect an AI agent to my Salesforce org, what can it do? Can it go haywire and delete data? Can it access records it shouldn't?

This page is meant to addresses those concerns.

## The Default: Your Permissions, No More, No Less

The external agent inherits the **authenticated user's full security context**:

- **Object-level access** (CRUD) — The agent can only interact with objects the user has permission to read, create, update, or delete.
- **Field-level security** (FLS) — Fields the user can't see are invisible to the agent. Fields the user can't edit are read-only to the agent.
- **Record sharing rules** — The agent respects the same sharing model as the user. Private records stay private.
- **Audit trail** — If the agent updates a record, the authenticated user's name appears as the editor. Every action is traceable to a named human.

This is by design. We use the authorization code flow exclusively, keeping a **human at the wheel** for every transaction. There are no service accounts. No autonomous agents operating without user context. Every MCP session is tied to a specific person who authenticated with their own credentials.

If you can't do it in the Lightning UI or over the REST API, you can't do it via MCP.

## Building Confidence: Incremental Permission Strategies

Since we’re early in the aged enterprise AI adoption, many organizations rightly want to move incrementally. Here are strategies to dial back what the agent can do, even within the bounds of the user's existing permissions.

### Start Read-Only

The simplest approach: use the `platform/sobject-reads` server. This server exposes only read operations — there is physically no tool available that can create, update, or delete a record. The risk of unintended data modification is zero.

This is where most organizations should start. A read-only chatbot that can answer questions about your data is immediately useful and carries no risk.

[Official sobject-reads documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/sobject-reads.html)

### Use Named Queries for Controlled Data Access

[Named Queries](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_named_query_intro.htm) are a recent Salesforce feature that works like stored procedures in a database. An administrator defines a specific SOQL query — exactly which objects, fields, filters, and relationships are included — and exposes it as a reusable, named API.

When you create a custom MCP tool backed by a Named Query, the administrator has **complete control** over what gets queried. The agent calls the tool; the tool executes the predefined query; there's no room for the agent to access anything outside what the admin specified. This is a powerful way to provide data access without exposing the full SOQL query capability.

### Build Custom Tools for Full Logic Control

For the most precise control over what the agent can do, define custom tools using:

- **Apex Invocable Actions** — Custom server-side logic invoked as a tool call
- **Apex REST endpoints** — Full control over request/response handling
- **Flows** — Declarative, admin-friendly automation exposed as tools

Custom tools let you implement business logic that goes beyond what the standard permission model captures. For example, you might allow the agent to update a Case status but only to specific values, or to create a record only if certain conditions are met.

[Official custom servers documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html)

### Restrict Access at the ECA Level

External Client Apps can be linked to [profiles and permission sets](https://help.salesforce.com/s/articleView?id=xcloud.preauth_user_app_access_through_eca.htm&type=5). This means you can control **which users can authenticate through which clients**:

- The IT team gets permission to use Cursor for development
- Sales reps can only access through Claude for CRM queries
- Support agents use ChatGPT with a read-only server

Different ECAs, different clients, different permission levels. We recommend [one ECA per client](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App#one-eca-per-client) for the cleanest governance.

## Authentication Security

### Why Auth Code Flow Only

We only support the OAuth authorization code flow. This is a deliberate security decision, not a missing feature.

The auth code flow requires a human to authenticate in a browser. Their identity becomes the security context for all subsequent operations. This ensures:

- Every transaction is traceable to a named user
- The user's permissions are the ceiling for what the agent can do
- There's no path for autonomous, unsupervised access

As of this writing, we have no plans to support client credentials flow, service accounts, or machine-to-machine authentication for MCP. For the time being, the human stays at the wheel.

### Why PKCE Is Required

PKCE (Proof Key for Code Exchange) prevents authorization code interception. During OAuth, the authorization code travels through the browser where it could theoretically be captured. PKCE ensures that only the client that initiated the request can exchange the code for a token.

It's a standard security measure for public clients and we require it for all MCP connections.

### Why Servers Are Disabled by Default

At GA, all MCP servers are disabled until an administrator explicitly enables them. This is a secure-by-default posture: capabilities that expose org data to external systems should require intentional administrative action.

This was a change from the beta, where enabling the feature automatically activated all available servers.

### Scope Changes from Beta to GA

| Beta | GA |
|------|-----|
| `api` `sfap_api` `refresh_token` `einstein_gpt_api` | `mcp_api` `refresh_token` |

The GA model consolidates MCP access into a single purpose-built scope. If you're migrating from beta, update scopes in both your ECA and client configuration. See the [official transition guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/beta-to-ga-transition.html).

### Why Dynamic Client Registration Is Not Supported

Dynamic Client Registration (DCR) allows MCP clients to register themselves automatically with the OAuth server, bypassing manual ECA setup. While convenient in consumer apps, it's problematic in the enterprise: administrators need to control which applications can access their org.

DCR is not on the roadmap. MCP clients that only support DCR are not compatible with Salesforce's hosted MCP servers. See [Configuring an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App#why-not-dynamic-client-registration) for more detail.

## MCP Gateways

A new category of products is emerging in the market: **MCP gateways**. These are similar to API gateways like Apigee, but purpose-built for the MCP protocol. They sit between MCP clients and servers, providing a centralized governance layer.

Examples include:

- [MuleSoft AI Gateway](https://www.mulesoft.com/platform/ai-gateway)
- [Natoma](https://natoma.ai/)
- [Arcade.dev](https://www.arcade.dev/)
- [MCP Manager](https://mcpmanager.ai/)

What these products offer:

- **Approved server registry** — A curated catalog of MCP servers that your organization has vetted and approved, across all vendors (not just Salesforce)
- **Centralized access controls** — Consistent policy enforcement regardless of which MCP server is being accessed
- **Advanced logging and audit trails** — Detailed records of every tool call, who made it, and what happened
- **Compliance solutions** — Particularly valuable for regulated industries (financial services, healthcare) and regions with strict data handling requirements (EU)

Salesforce has strong built-in security controls, but many other platforms don't. Enterprises that deploy MCP across multiple vendors — connecting agents to Salesforce, Snowflake, internal APIs, and third-party services — may benefit from a gateway that provides **consistent governance across all their MCP servers**, not just ours.