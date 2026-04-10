# Configuring an External Client App

The [official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) walks through the step-by-step process of creating an External Client App (ECA) for MCP. This page is intended to explain more about *why* each setting is relevant.

## Why an External Client App?

External Client Apps are the [modern evolution of Connected Apps](https://help.salesforce.com/s/articleView?id=sf.connected_apps_and_external_client_apps_features.htm). Connected Apps are legacy and **not supported** for MCP, so don’t try to use them.

ECAs were designed with modern security patterns in mind: PKCE support, stricter scope management, and better administrative controls. They’re the only mechanism we support for MCP authentication, and there are no plans to change that.

## Setting Up the ECA

Follow the [official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) for the step-by-step instructions. You'll need:

- A **callback URL** appropriate for your MCP client (see below)
- **OAuth scopes:** `mcp_api` and `refresh_token` are all that’s needed. Since clients don’t request any of our API scopes, the access tokens can’t be used to reach the REST APIs directly. This improves security, since you can enable only the MCP servers you’re interested in and avoid granting any other access.
- **Security settings:** JWT-based access tokens and PKCE enabled; everything else can stay deselected

The rest of this page explains what each of these settings does and why it's configured this way.

## Understanding the Authentication Settings

### Auth Code Flow Only

We’ve made a deliberate security decision to require the authorization code flow because it keeps a **human at the wheel** for every transaction.

When a user authenticates via OAuth, their identity and permissions become the security context for all subsequent MCP operations. If that user can't update a record in the Lightning UI or via the REST API, they can't update it via MCP either. The agent inherits the user's field-level security, CRUD permissions, sharing rules, and record-level access.

We have no plans to support service accounts or machine-to-machine flows for MCP as of this writing. This keeps every MCP transaction traceable to a named human user. When the agent updates a record, that person's name appears in the audit trail as the editor.

For a deeper discussion of why this matters and how to manage it, see [Security and Permissions](https://github.com/forcedotcom/mcp-hosted/wiki/Security-and-Permissions).

### Using (or Avoiding) a Client Secret in Auth

The official setup guide instructs you to deselect "Require Secret for Web Server Flow," which matches the general pattern for PKCE-based auth flows. Software installed on a specific device (like a mobile app or desktop app) can theoretically be decompiled and examined, exposing a client secret embedded in that app. A malicious actor could then use the client ID and secret together to impersonate a given app when it attempts to access Salesforce. PKCE uses an extra step in the auth flow to avoid the need for a client secret to be stored or held by the client. (See the next section.)

Since the initial wave of MCP clients made heavy use of locally installed software, we leaned into the option of using PKCE. But now that clients like ChatGPT and Claude are more widely adopted, other options exist. Both those apps have web-based versions that can be trusted to hold the client secret.  when that secret can be held and presented reliably, it can provide an extra level of assurance to Salesforce administrators who can know that the client in question is allowed to connect to that particular Salesforce org. The client ID and secret will be unique to that single org. Moreover, the administrator themselves would have had to create the External Client App and copy-paste the client ID and secret from Salesforce into the client configuration. The client secret is never shared anywhere else.

Thus, expect the best practices thinking on the use of client secret to evolve. Today, we’re holding to our original stance — no client secret distribution — just in case a client is used that can be decompiled. But in the correct circumstances, the External Client App in Salesforce can be set to require a client secret, which can be placed in the MCP client and presented during the auth flows.

### PKCE Explained

PKCE (Proof Key for Code Exchange, pronounced "pixie") prevents authorization code interception attacks. In the OAuth flow, the client generates a random secret (code verifier), hashes it (code challenge), and sends the hash with the authorization request. When exchanging the authorization code for a token, the client proves it initiated the original request by presenting the unhashed verifier.

This matters because the authorization code travels through the browser, where it could theoretically be intercepted. PKCE ensures that even if someone captures the code, they can't exchange it for a token without the original verifier. This protects the auth flow when connecting to Salesforce.
### How `.well-known` Works with MCP

Unlike many OAuth integrations where the developer manually configures auth endpoints, the MCP protocol uses a discovery mechanism. When an MCP client first connects to a Salesforce MCP server URL, it receives a `401` response that points to a `.well-known` endpoint. That endpoint exposes metadata telling the client exactly how to authenticate — which OAuth flows are supported, which endpoints to use, and what scopes are available.

This is significant because External Client Apps support many authentication methods, most of which don't work in popular MCP clients. The `.well-known` metadata narrows the options to what actually works, preventing misconfiguration before it happens.

The MCP specification documents this flow in detail: [Authorization Server Discovery](https://modelcontextprotocol.io/specification/draft/basic/authorization#authorization-server-discovery-sequence-diagram). We don’t need to re-explain the full sequence here, but the key is that in MCP, the server tells the client how to authenticate, not the other way around. This is how we ensure that all clients follow the same secure path.
### JWT Access Tokens

We require JWT-based access tokens (not opaque tokens). JWTs are self-contained — they carry the user's identity and permissions within the token itself. This allows the MCP server to validate tokens without making a separate callout to Salesforce on every request, improving performance and reliability.
## One ECA Per Client

We strongly recommend creating **one External Client App per actual MCP client** (one for Claude, one for ChatGPT, one for Cursor, etc.) rather than sharing a single ECA across multiple clients.

The rationale:

- **Auditability** — You can track usage patterns per client and understand how each tool is being used
- **Policy control** — ECAs can be linked to [profiles and permission sets](https://help.salesforce.com/s/articleView?id=xcloud.preauth_user_app_access_through_eca.htm&type=5). This means you can restrict which users can authenticate through which clients. For example, the IT team might have permission to use Cursor for development, while sales reps only have access through Claude for CRM queries.
- **Revocation** — If you need to disable access for a specific client, you can do so without affecting others

Multiple callback URLs in a single ECA are technically possible, but we don't recommend this pattern. Separate ECAs give you cleaner governance.
## Callback URLs

Each MCP client has its own callback URL. Here are the common ones for quick reference:

| Client            | Callback URL                                       |
| ----------------- | -------------------------------------------------- |
| Postman (desktop) | `https://oauth.pstmn.io/v1/callback`               |
| Postman (web)     | `https://oauth.pstmn.io/v1/browser-callback`       |
| Claude (web)      | `https://claude.ai/api/mcp/auth_callback`          |
| Cursor            | `cursor://anysphere.cursor-mcp/oauth/callback`     |
| ChatGPT           | Copy from ChatGPT's Advanced settings (may change) |
| Other clients     | Consult the provider's documentation               |

Callback URLs change as clients evolve. When in doubt, check the client's own documentation for the current value.

## Scope Changes from Beta to GA

| Beta Scopes | GA Scopes |
|-------------|-----------|
| `api` `sfap_api` `refresh_token` `einstein_gpt_api` | `mcp_api` `refresh_token` |

If you're migrating from the beta, update the scopes in both your External Client App and in each connected MCP client. The old scopes will not work with the GA service (represented by a different URL).

For the full beta-to-GA migration guide, see the [official transition documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/beta-to-ga-transition.html).

## ECA Propagation Delay

After creating or modifying an External Client App, it may take **up to 30 minutes** to become operational worldwide. This is geography-dependent and similar to DNS propagation — different regions update at different speeds. If your MCP client can't authenticate immediately after creating the ECA, wait and retry.

See [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations) for this and other timing considerations.

## Why Not Dynamic Client Registration?

Dynamic client registration (DCR) allows a client application to register itself programmatically with an OAuth server, skipping the manual ECA setup. This is convenient in consumer applications, but problematic in the enterprise.

Salesforce administrators need to retain control over which applications can access their org. DCR would allow any MCP client to self-register and begin requesting access, bypassing the admin's decision about which tools are appropriate for their organization. Given the security implications, there are no plans on the roadmap to support DCR.

Certain MCP clients may only support authentication via DCR, and those clients are not compatible with Salesforce's hosted MCP servers. Work with the client vendor to explore other authentication options.

## Next Step

Proceed to [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client).
