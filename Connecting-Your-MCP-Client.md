# Connecting Your MCP Client

The [official client connection guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html) covers per-client setup instructions. This page provides the context around those instructions: what information you need, why the URL patterns look the way they do, and how to think about the connection process regardless of which client you use.

## What You'll Need

Every MCP client requires the same three pieces of information:

1. **MCP server URL** — identifies which server and org you're connecting to (see [URL Patterns](#understanding-the-url-patterns) below)
2. **OAuth Client ID** — the consumer key from your [External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App)
3. **OAuth Client Secret** — from the same ECA (see [why secrets matter](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App#why-require-a-client-secret))

That's it. The specifics of *where* you enter these values differ by client, but the information itself is consistent.

## A Note on Terminology

Different MCP clients use different terms for essentially the same thing. ChatGPT calls them "connectors" or "apps." Claude calls them "connectors." Cursor uses a JSON configuration file. Postman treats them as a type of request.

Don't get hung up on naming — these are relatively arbitrary terms in a young ecosystem. At the end of the day, every client does the same three things:

1. Establishes an MCP-based connection to Salesforce
2. Uses the protocol to discover and call tools
3. Sends the results to the supporting LLM for processing and response

## Recommended: Start with Postman

We recommend Postman as your first MCP client, regardless of which client you ultimately plan to use in production. There are two reasons:

1. **It's free.** No subscription required for MCP testing.
2. **It isolates the server from the LLM.** When something doesn't work, the first question is always "is it the MCP server or the AI client?" Postman removes the LLM from the equation entirely — you see the raw tool calls and responses. If it works in Postman, any issue is client-specific.

Use `platform/sobject-all` as your test server. It provides full CRUD access and is a good baseline for validating that authentication, permissions, and tools are all working correctly.

See [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) for a detailed walkthrough.

## Connecting Popular Clients

Rather than replicating per-client configuration steps (which go stale fast as clients evolve), we link to each client's own documentation alongside the Salesforce-specific setup guide.

### Postman

- [Salesforce setup guide for Postman](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/postman.html)
- [Postman documentation](https://learning.postman.com/docs/getting-started/overview/)

### Claude

- [Salesforce setup guide for Claude](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html)
- [Claude help center](https://support.anthropic.com/)

### ChatGPT

- [Salesforce setup guide for ChatGPT](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/chatgpt.html)
- [OpenAI developer mode documentation](https://platform.openai.com/docs/guides/tools)
- Note: OpenAI uses terms like "connector" and "app" — these map to MCP server connections.

### Cursor

- [Salesforce setup guide for Cursor](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/cursor.html)
- [Cursor MCP documentation](https://docs.cursor.com/context/model-context-protocol)

### Microsoft Copilot

Microsoft has announced MCP support for Copilot Studio and the broader Copilot ecosystem. Support is still maturing — check Microsoft's documentation for the latest on MCP client capabilities and configuration.

## Understanding the URL Patterns

### Why So Many URLs?

The MCP protocol doesn't support query parameters or headers for identifying which server or org type you're connecting to during the initial discovery phase. Everything must be expressed in the **URL path**. We also need to account for:

- **Production vs. sandbox vs. scratch org differences** — these require different OAuth endpoints (`login.salesforce.com` vs. `test.salesforce.com`)
- **Orgs that require My Domain login** — some orgs have disabled `login.salesforce.com` entirely, so we need to encode the custom domain in the URL

This is consistent with how Salesforce authentication has always worked. For the full technical deep dive on why the URL is structured this way, see [Why Sandbox URLs Are Different](https://github.com/forcedotcom/mcp-hosted/wiki/writeup-sandbox-urls).

### URL Reference

**Developer Edition orgs:**
```
https://api.salesforce.com/platform/mcp/v1/{servername}
https://api.salesforce.com/platform/mcp/v1/d/{mydomainname}/develop/{servername}
```

**Sandbox orgs:**
```
https://api.salesforce.com/platform/mcp/v1/sandbox/{servername}
https://api.salesforce.com/platform/mcp/v1/d/{mydomainname}--{sandboxname}/sandbox/{servername}
```

**Scratch orgs:**
```
https://api.salesforce.com/platform/mcp/v1/sandbox/{servername}
https://api.salesforce.com/platform/mcp/v1/d/{mydomainname}/scratch/{servername}
```

**Production orgs (all other):**
```
https://api.salesforce.com/platform/mcp/v1/{servername}
https://api.salesforce.com/platform/mcp/v1/d/{mydomainname}/{servername}
```

The **My Domain URL option** (the `/d/` variant) is recommended for all orgs and **required** for orgs that have disabled login from `login.salesforce.com` or `test.salesforce.com`. If a user's org has this restriction and they try the non-My-Domain URL, authentication will fail.

### Finding Your My Domain Name

Your My Domain name is found in **Setup → My Domain → My Domain Name**. For more on My Domain in Salesforce, see the [My Domain help documentation](https://help.salesforce.com/s/articleView?id=sf.domain_name_overview.htm).

**Sandbox org example:**

![My Domain in a sandbox org](./images/My-domain-sandbox.png)

This org's My Domain name is `aws240gs0-dev-ed--testsandbo`, so its MCP URL would be:
```
https://api.salesforce.com/platform/mcp/v1/d/aws240gs0-dev-ed--testsandbo/sandbox/platform/sobject-all
```

**Developer Edition org example:**

![My Domain in a Developer Edition org](./images/My-Domain-Developer-Edition.png)

This org's My Domain name is `dky00000fejyf2au-dev-ed`, so its MCP URL would be:
```
https://api.salesforce.com/platform/mcp/v1/d/dky00000fejyf2au-dev-ed/develop/platform/sobject-all
```

### URL Patterns for Custom Servers

> **Note:** The examples above use standard servers (e.g., `platform/sobject-all`). Custom servers follow the same URL structure, substituting the custom server's domain and name. We're confirming with engineering whether the `/d/{mydomainname}` pattern applies identically to custom server URLs — check back for updates.

## Next Step

Proceed to [Testing and Evaluating Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Evaluating-Your-MCP-Client).
