The [official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) walks through the step-by-step process of creating an External Client App (ECA) for MCP. This page explains more about *why* each setting is relevant and how to harden your configuration for production.

## Why an External Client App?

External Client Apps are the [modern evolution of Connected Apps](https://help.salesforce.com/s/articleView?id=sf.connected_apps_and_external_client_apps_features.htm). Connected Apps are legacy and **not supported** for MCP, so don't try to use them.

ECAs were designed with modern security patterns in mind: PKCE support, stricter scope management, and better administrative controls. They're the only mechanism we support for MCP authentication, and there are no plans to change that.

## Minimal Setup (Testing and Sandboxes)

This is the fastest path to a working connection. These settings are sufficient to connect an MCP client to a developer org or sandbox and start testing.

1. Navigate to **Setup → External Client App Manager** and create a new External Client App.
2. Enable OAuth and configure a **callback URL** for your MCP client (see [Callback URLs](#callback-urls) below).
3. Add the following **OAuth scopes**:
   - `mcp_api` — Access Salesforce hosted MCP servers
   - `refresh_token` — Perform requests at any time
4. Under **Security Settings**:
   - Enable **Require Proof Key for Code Exchange (PKCE)**
   - Enable **Issue JWT-based access tokens for named users**
   - Deselect everything else (all Flow Enablement checkboxes should be off)

With these settings, any user in the org can authenticate through this ECA and reach the MCP servers you've enabled. This works for your testing phase; refer to the next section before deploying to production..

## Hardening the Integration for Production

Once you’ve confirmed your integration works, consider each of the following options before going live. They’re independent of each other — adopt whichever ones fit your security requirements.

### Require a Client Secret

Enabling “Require Secret for Web Server Flow” and “Require Secret for Refresh Token Flow” adds an extra layer of assurance: the MCP client must present both the client ID *and* a secret during authentication. This lets administrators confirm that the connecting client is the specific application they authorized, not just any app that happens to know the client ID.

**Use this when your MCP client is a web application** (like Claude on claude.ai or ChatGPT). Web apps store the secret on a server, where can stay protected.

**Don’t use this for desktop clients** unless you can confirm with the vendor the secret is stored securely Software installed on a device can theoretically be decompiled and examined, exposing an embedded secret. PKCE already protects the auth flow in this scenario.

When enabled, copy the client ID and secret from the ECA in Salesforce and paste them into your MCP client’s configuration. The secret is unique to that single org and is never shared anywhere else.

### Restrict Access with Permission Sets

By default, any user in the org can authenticate through a new ECA. To limit access to a specific group of users:

1. Create a **custom Permission Set** for MCP access.
2. In the ECA’s **OAuth Policies**, set Permitted Users to **”Admin approved users are pre-authorized.”** See [Pre-Authorize User and App Access Through an External Client App](https://help.salesforce.com/s/articleView?id=xcloud.preauth_user_app_access_through_eca.htm&type=5).
3. Associate the Permission Set with the ECA.

Only users assigned that Permission Set will be able to authenticate. This is the primary mechanism for controlling *who* can use a given MCP client — see [One ECA Per Client](#one-eca-per-client) for how this enables per-client user policies.

### Enforce IP Restrictions

If your MCP client connects from known IP ranges, you can restrict the ECA to only accept connections from those addresses. Enable **”Enforce IP Restrictions”** in the ECA’s OAuth Policies. See [Manage OAuth Access Policies for an External Client App](https://help.salesforce.com/s/articleView?id=xcloud.connected_app_manage_oauth.htm&type=5).

Note that some MCP clients may use IP ranges that exceed the Salesforce IP allowlist limit. Verify this with your client vendor before enabling.

### Shorten Refresh Token Lifetime

By default, refresh tokens have a long lifetime. For production use, consider selecting **”Expire refresh token after specific time”** and setting the validity period to 30 days or less. This limits the window of exposure if a token is ever leaked and forces users to re-authenticate periodically.

If you use refresh tokens, also enable **”Enable Refresh Token Rotation”** so that each use of a refresh token issues a new one, invalidating the old token.

### Enable Single Logout

When enabled, revoking a user’s Salesforce session also terminates their MCP client session. This is useful for organizations that need to ensure access is immediately cut when a user’s session ends — for example, when disabling a departing employee’s access.

See [Enable Single Logout](https://help.salesforce.com/s/articleView?id=xcloud.shr_oauth_access_policies_enable_single_logout.htm&type=5) for configuration details.

## Understanding the Authentication Settings

### Auth Code Flow Only

We’ve made a deliberate security decision to require the authorization code flow because it keeps a **human at the wheel** for every transaction.

When a user authenticates via OAuth, their identity and permissions become the security context for all subsequent MCP operations. If that user can’t update a record in the Lightning UI or via the REST API, they can’t update it via MCP either. The agent inherits the user’s field-level security, CRUD permissions, sharing rules, and record-level access.

We have no plans to support service accounts or machine-to-machine flows for MCP as of this writing. This keeps every MCP transaction traceable to a named human user. When the agent updates a record, that person’s name appears in the audit trail as the editor.

For a deeper discussion of why this matters and how to manage it, see [Security and Permissions](https://github.com/forcedotcom/mcp-hosted/wiki/Security-and-Permissions).

### PKCE Explained

PKCE (Proof Key for Code Exchange, pronounced “pixie”) prevents authorization code interception attacks. In the OAuth flow, the client generates a random secret (code verifier), hashes it (code challenge), and sends the hash with the authorization request. When exchanging the authorization code for a token, the client proves it initiated the original request by presenting the unhashed verifier.

This matters because the authorization code travels through the browser, where it could theoretically be intercepted. PKCE ensures that even if someone captures the code, they can’t exchange it for a token without the original verifier. This protects the auth flow when connecting to Salesforce.

### How `.well-known` Works with MCP

Unlike many OAuth integrations where the developer manually configures auth endpoints, the MCP protocol uses a discovery mechanism. When an MCP client first connects to a Salesforce MCP server URL, it receives a `401` response that points to a `.well-known` endpoint. That endpoint exposes metadata telling the client exactly how to authenticate — which OAuth flows are supported, which endpoints to use, and what scopes are available.

This is significant because External Client Apps support many authentication methods, most of which don’t work in popular MCP clients. The `.well-known` metadata narrows the options to what actually works, preventing misconfiguration before it happens.

The MCP specification documents this flow in detail: [Authorization Server Discovery](https://modelcontextprotocol.io/specification/draft/basic/authorization#authorization-server-discovery-sequence-diagram). We don’t need to re-explain the full sequence here, but the key is that in MCP, the server tells the client how to authenticate, not the other way around. This is how we ensure that all clients follow the same secure path.

### JWT Access Tokens

We require JWT-based access tokens (not opaque tokens). JWTs are self-contained — they carry the user’s identity and permissions within the token itself. This allows the MCP server to validate tokens without making a separate callout to Salesforce on every request, improving performance and reliability.

## One ECA Per Client

We strongly recommend creating **one External Client App per actual MCP client** (one for Claude, one for ChatGPT, one for Cursor, etc.) rather than sharing a single ECA across multiple clients.

The rationale:

- **Auditability** — You can track usage patterns per client and understand how each tool is being used
- **Policy control** — ECAs can be linked to [profiles and permission sets](https://help.salesforce.com/s/articleView?id=xcloud.preauth_user_app_access_through_eca.htm&type=5). This means you can restrict which users can authenticate through which clients. For example, the IT team might have permission to use Cursor for development, while sales reps only have access through Claude for CRM queries.
- **Revocation** — If you need to disable access for a specific client, you can do so without affecting others

Multiple callback URLs in a single ECA are technically possible, but we don’t recommend this pattern. Separate ECAs give you cleaner governance.

## Callback URLs

Each MCP client has its own callback URL. Here are the common ones for quick reference:

| Client            | Callback URL                                       |
| -–––––––– | ––––––––––––––––––––––––– |
| Postman (desktop) | `https://oauth.pstmn.io/v1/callback`               |
| Postman (web)     | `https://oauth.pstmn.io/v1/browser-callback`       |
| Claude (web)      | `https://claude.ai/api/mcp/auth_callback`          |
| Cursor            | `cursor://anysphere.cursor-mcp/oauth/callback`     |
| ChatGPT           | Copy from ChatGPT’s Advanced settings (may change) |
| Other clients     | Consult the provider’s documentation               |

Callback URLs change as clients evolve. When in doubt, check the client’s own documentation for the current value.

## Scope Changes from Beta to GA

| Beta Scopes | GA Scopes |
|-––––––|-–––––|
| `api` `sfap_api` `refresh_token` `einstein_gpt_api` | `mcp_api` `refresh_token` |

If you’re migrating from the beta, update the scopes in both your External Client App and in each connected MCP client. The old scopes will not work with the GA service (represented by a different URL).

For the full beta-to-GA migration guide, see the [official transition documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/beta-to-ga-transition.html).

## ECA Propagation Delay

After creating or modifying an External Client App, it may take **up to 30 minutes** to become operational worldwide. This is geography-dependent and similar to DNS propagation — different regions update at different speeds. If your MCP client can’t authenticate immediately after creating the ECA, wait and retry.

See [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations) for this and other timing considerations.

## Why Not Dynamic Client Registration?

Dynamic client registration (DCR) allows a client application to register itself programmatically with an OAuth server, skipping the manual ECA setup. This is convenient in consumer applications, but problematic in the enterprise.

Salesforce administrators need to retain control over which applications can access their org. DCR would allow any MCP client to self-register and begin requesting access, bypassing the admin’s decision about which tools are appropriate for their organization. Given the security implications, there are no plans on the roadmap to support DCR.

Certain MCP clients may only support authentication via DCR, and those clients are not compatible with Salesforce’s hosted MCP servers. Work with the client vendor to explore other authentication options.

## Next Step

Proceed to [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client).
