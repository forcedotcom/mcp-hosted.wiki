# Known Limitations

These are current constraints to be aware of when working with Salesforce's hosted MCP servers. We'll update this page as limitations are addressed in future releases.

## External Client Apps in Scratch Orgs

External Client Apps (ECAs) **cannot be created directly in scratch orgs** using the Setup UI. The workaround is to create the ECA in a developer hub org, add it to an unlocked or managed package, and install the package in the target scratch org.

This affects anyone using scratch orgs for development and testing of MCP integrations.

## ECA Propagation Delay

After creating or modifying an External Client App, it may take **up to 30 minutes** to become operational worldwide. This delay is geography-dependent and similar to DNS propagation — different regions update at different speeds.

If your MCP client can't authenticate immediately after creating or modifying an ECA, wait and retry before investigating other causes.

## Server Activation Delay

After toggling a server on or off in **Setup → API Catalog → MCP Servers**, the change can take **up to 2 minutes** to take effect. If a client receives a 404 error immediately after activation, wait briefly and retry.

## Experience Cloud URLs Not Yet Supported

Experience Cloud sites (branded portals with custom domains like `partners.acme.com`) are **not yet supported** in MCP server URLs. Support is planned for a future release.

Orgs that use My Domain (custom subdomains like `acme.my.salesforce.com`) *are* supported — see [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client#understanding-the-url-patterns) for URL patterns.

## API Quota Consumption

MCP tool calls consume API calls against your org's daily API quota. Each tool invocation counts as one or more API calls depending on the tool.

Monitor usage in **Setup → Company Information → API Requests, Last 24 Hours**. Orgs with heavy MCP usage and low API limits may need to request a quota adjustment from Salesforce.

## `mcp-remote` Library Not Supported

The [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) npm package — used by some MCP clients to bridge STDIO-based connections to HTTP-based MCP servers — is **not supported** for use with Salesforce's hosted MCP servers.

If your preferred MCP client only supports STDIO and relies on `mcp-remote` to connect to remote servers, that configuration will not work reliably. Use clients with **native OAuth/HTTP MCP support** (Claude, ChatGPT, Cursor, Postman all have this). If your client doesn't support native remote connections, work with the vendor to request this capability.
