# Why MCP Server URLs Differ for Sandbox vs Production

- Author: Ross
- Contributors: N/A
- Date Created: yesterday
- Date Updated: today

## Background Context

When connecting an MCP client to a Salesforce org, users must provide a URL that points to the hosted MCP server. The team initially explored whether a single, unified URL could work for both production and sandbox orgs. After investigation, we've determined that separate URLs are required—and this aligns with how Salesforce authentication has always worked.

This document explains the reasoning.

## Needs and Requirements

- **Route users to the correct login endpoint**: Production orgs authenticate via `login.salesforce.com`, while sandbox orgs authenticate via `test.salesforce.com`. The MCP server must know which one to use.
- **Support future expansion**: My Domain and Experience Cloud will require customer-specific authentication URLs, not just the two generic ones.
- **Work within MCP protocol constraints**: The MCP specification doesn't provide a mechanism to pass org-type metadata. The URL is the only information we have.
- **Maintain consistency with existing Salesforce patterns**: Customers already manage different URLs for different environments. Introducing a novel approach creates confusion and risk.

## Solution Ideas

The approach we're using encodes the environment type in the URL path.

| Environment | MCP Server URL |
|-------------|----------------|
| Production / Developer Org | `https://api.salesforce.com/platform/mcp/v1/<server-name>` |
| Sandbox / Scratch Org | `https://api.salesforce.com/platform/mcp/v1/sandbox/<server-name>` |

The `/sandbox/` segment tells our backend to redirect OAuth to `test.salesforce.com` instead of `login.salesforce.com`.

### Why not query parameters?
We investigated using a query parameter (e.g., `?env=sandbox`), but this doesn't work reliably within the MCP protocol flow.

### Why not auto-detect?
There's no way for the MCP server to determine the org type before authentication happens—authentication is how we'd find out, but we need to know *before* we can authenticate.

## Outcomes: What Is Success?

- Users connect MCP clients to sandbox orgs using the sandbox URL and to production orgs using the production URL—just as they already do with other Salesforce tools
- The pattern extends naturally to My Domain and Experience Cloud when those are supported
- No novel authentication flows that deviate from established Salesforce behavior, creating significant work for Identity and others

## Appendix

### How Salesforce Login Has Always Worked

What’s described here is not new for MCP. Every Salesforce tool, integration, and API client has always needed to know whether it's connecting to production or sandbox:

| What You're Doing | Production | Sandbox |
|-------------------|------------|---------|
| Log in via browser | `login.salesforce.com` | `test.salesforce.com` |
| Salesforce CLI authentication | `--instance-url login.salesforce.com` | `--instance-url test.salesforce.com` |
| OAuth authorization endpoint | `login.salesforce.com/services/oauth2/authorize` | `test.salesforce.com/services/oauth2/authorize` |
| **MCP Server (our approach)** | `.../v1/<server>` | `.../v1/sandbox/<server>` |

Customers are already accustomed to this. Salesforce documentation, Trailhead modules, and countless integrations all reinforce this pattern.

### Why Deviating Would Be Risky

Attempting to create a "magic" unified URL would mean:

1. **Inventing new auth behavior** that doesn't exist elsewhere in Salesforce
2. **Confusing customers** who expect the sandbox/production distinction they've used for years
3. **Creating technical debt** when we need to support My Domain and Experience Cloud anyway

### Future: My Domain and Experience Cloud

The `/sandbox/` pattern is just the beginning. Coming requirements include:

- **My Domain**: Orgs with custom subdomains like `acme.my.salesforce.com`. Some admins *mandate* My Domain login—the generic `login.salesforce.com` is blocked entirely for these orgs.
- **Experience Cloud**: Fully custom portal domains like `partners.acme.com`.

These will require encoding the customer-specific domain in the URL path. The current sandbox/production split establishes the pattern we'll extend.

### Sources

- [Salesforce Login URLs - Apex Hours](https://www.apexhours.com/salesforce-login/)
- [Set the My Domain Login Policy - Salesforce Help](https://help.salesforce.com/s/articleView?id=sf.domain_name_setting_login_policy.htm&language=en_US&type=5)
- [Accessing Sandboxes - Salesforce Help](https://help.salesforce.com/s/articleView?id=sf.data_sandbox_accessing_sandbox.htm&language=en_US&type=5)
