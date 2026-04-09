# Configuring an External Client App

The [official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) walks through the step-by-step process of creating an External Client App (ECA) for MCP. This page explains *why* each setting matters and provides the context that doesn't fit in a procedural guide.

## Why an External Client App?

External Client Apps are the [modern evolution of Connected Apps](https://help.salesforce.com/s/articleView?id=sf.connected_apps_and_external_client_apps_features.htm). Connected Apps are legacy and **not supported** for MCP — don't try to use them.

ECAs were designed with modern security patterns in mind: PKCE support, stricter scope management, and better administrative controls. They're the only mechanism we support for MCP authentication, and we have no plans to change that.

## Setting Up the ECA

Follow the [official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) for the step-by-step instructions. You'll need:

- A **callback URL** appropriate for your MCP client (see below)
- **OAuth scopes:** `mcp_api` and `refresh_token` — that's it. Just two scopes. The beta required four (`api`, `sfap_api`, `refresh_token`, `einstein_gpt_api`); GA consolidates MCP access into the purpose-built `mcp_api` scope.
- **Security settings:** JWT-based access tokens and PKCE enabled; everything else deselected

The rest of this page explains what each of these settings does and why it's configured this way.

## Understanding the Authentication Settings

### Why Auth Code Flow Only

This is a deliberate security decision, not a limitation. We require the authorization code flow because it keeps a **human at the wheel** for every transaction.

When a user authenticates via OAuth, their identity and permissions become the security context for all subsequent MCP operations. If that user can't update a record in the Lightning UI or via the REST API, they can't update it via MCP either. The agent inherits the user's field-level security, CRUD permissions, sharing rules, and record-level access — no more, no less.

We have no plans to support service accounts or machine-to-machine flows for MCP. Every MCP transaction should be traceable to a named human user. This isn't just about security — it's about accountability. When the agent updates a record, that person's name appears in the audit trail as the editor.

For a deeper discussion of why this matters and how to manage it, see [Security and Permissions](https://github.com/forcedotcom/mcp-hosted/wiki/Security-and-Permissions).

### Why Require a Client Secret

The official setup guide instructs you to deselect "Require Secret for Web Server Flow," and that's correct for the PKCE-based flow used by MCP. But you should understand the role of the client secret more broadly.

The consumer key (client ID) is visible to anyone who inspects network traffic or reads a configuration file. The client secret, by contrast, is only visible to an administrator in Salesforce Setup. When an administrator copies the secret into a client configuration, they're expressing **consent** — confirming that they've authorized this specific client to connect.

This is about administrator control, not just authentication mechanics. Without it, the client ID alone could theoretically enable unauthorized connection attempts.

### How `.well-known` Works with MCP

Unlike many OAuth integrations where the developer manually configures auth endpoints, the MCP protocol uses a discovery mechanism. When an MCP client first connects to a Salesforce MCP server URL, it receives a `401` response that points to a `.well-known` endpoint. That endpoint exposes metadata telling the client exactly how to authenticate — which OAuth flows are supported, which endpoints to use, and what scopes are available.

This is significant because External Client Apps support many authentication methods, most of which don't work in popular MCP clients. The `.well-known` metadata narrows the options to what actually works, preventing misconfiguration before it happens.

The MCP specification documents this flow in detail: [Authorization Server Discovery](https://modelcontextprotocol.io/specification/draft/basic/authorization#authorization-server-discovery-sequence-diagram). We don't need to re-explain the full sequence here, but the key takeaway is: **the server tells the client how to authenticate**, not the other way around. This is how we ensure that all clients follow the same secure path.

### PKCE Explained

PKCE (Proof Key for Code Exchange, pronounced "pixie") prevents authorization code interception attacks. In the OAuth flow, the client generates a random secret (code verifier), hashes it (code challenge), and sends the hash with the authorization request. When exchanging the authorization code for a token, the client proves it initiated the original request by presenting the unhashed verifier.

This matters because the authorization code travels through the browser, where it could theoretically be intercepted. PKCE ensures that even if someone captures the code, they can't exchange it for a token without the original verifier. It's required for all MCP connections to Salesforce.

### JWT Access Tokens

We require JWT-based access tokens (not opaque tokens). JWTs are self-contained — they carry the user's identity and permissions within the token itself. This allows the MCP server to validate tokens without making a separate callout to Salesforce on every request, improving performance and reliability.

## One ECA Per Client

We strongly recommend creating **one External Client App per actual MCP client** (one for Claude, one for ChatGPT, one for Cursor, etc.) rather than sharing a single ECA across multiple clients.

The rationale:

- **Auditability** — You can track usage patterns per client and understand how each tool is being used
- **Policy control** — ECAs can be linked to [profiles and permission sets](https://help.salesforce.com/s/articleView?id=sf.external_client_apps_policy.htm). This means you can restrict which users can authenticate through which clients. For example, the IT team might have permission to use Cursor for development, while sales reps only have access through Claude for CRM queries.
- **Revocation** — If you need to disable access for a specific client, you can do so without affecting others

Multiple callback URLs in a single ECA are technically possible, but we don't recommend this pattern. Separate ECAs give you cleaner governance.

## Callback URLs

Each MCP client has its own callback URL. Here are the common ones for quick reference:

| Client | Callback URL |
|--------|-------------|
| Postman (desktop) | `https://oauth.pstmn.io/v1/callback` |
| Postman (web) | `https://oauth.pstmn.io/v1/browser-callback` |
| Claude (web) | `https://claude.ai/api/mcp/auth_callback` |
| Cursor | `cursor://anysphere.cursor-mcp/oauth/callback` |
| ChatGPT | Copy from ChatGPT's Advanced settings (may change) |
| Other clients | Consult the provider's documentation |

Callback URLs change as clients evolve. When in doubt, check the client's own documentation for the current value.

## Scope Changes from Beta to GA

| Beta Scopes | GA Scopes |
|-------------|-----------|
| `api` `sfap_api` `refresh_token` `einstein_gpt_api` | `mcp_api` `refresh_token` |

If you're migrating from the beta, update the scopes in both your External Client App and in each connected MCP client. The old scopes will not work with the GA service.

For the full beta-to-GA migration guide, see the [official transition documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/beta-to-ga-transition.html).

## ECA Propagation Delay

After creating or modifying an External Client App, it may take **up to 30 minutes** to become operational worldwide. This is geography-dependent and similar to DNS propagation — different regions update at different speeds. If your MCP client can't authenticate immediately after creating the ECA, wait and retry.

See [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations) for this and other timing considerations.

## Why Not Dynamic Client Registration?

Dynamic client registration (DCR) allows a client application to register itself programmatically with an OAuth server, skipping the manual ECA setup. This is convenient in consumer applications, but problematic in the enterprise.

Salesforce administrators need to retain control over which applications can access their org. DCR would allow any MCP client to self-register and begin requesting access, bypassing the admin's decision about which tools are appropriate for their organization. Given the security implications, there are **no plans on the roadmap** to support DCR.

Some MCP clients only support authentication via DCR — those clients are not compatible with Salesforce's hosted MCP servers. Work with the client vendor to explore other authentication options.

## Next Step

Proceed to [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client).
