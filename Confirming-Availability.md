# Confirming Availability

Before connecting an MCP client, confirm that your Salesforce org can use hosted MCP servers and that the servers you need are activated.

## Is Your Org Eligible?

Hosted MCP servers require **Enterprise Edition or above**. If you're on a lower edition, this feature is not available.

For eligible orgs, MCP server capability is auto-enabled. However, some orgs may have opted out of automatic enablement of new features. If you have a sufficient license but the MCP service isn't available, contact Salesforce Support and request that the `MCPService` permission be enabled for your org.

## Activating MCP Servers

At GA, MCP servers are **disabled by default** in your org. This is a deliberate security posture: capabilities that expose data to external systems should require an intentional administrator action to turn on.

To activate servers:

1. Navigate to **Setup → API Catalog → MCP Servers**
2. Toggle on the individual servers your team needs

For detailed instructions, see the [official activation guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/activate-mcp-servers.html).

Server activation may take up to 2 minutes to take effect. If a client can't connect immediately after activation, wait a moment and retry.

## Scratch Org Considerations

Scratch orgs require the `SalesforceHostedMCP` feature in your scratch org definition file. There's an important caveat: **External Client Apps cannot be created directly in scratch orgs** using the Setup UI. The workaround is to create the ECA in a developer hub org, package it, and install the package in the target scratch org.

See [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations) for more details on this and other constraints.

## API Quota

MCP tool calls consume API calls against your org's daily API quota. For most orgs this isn't a concern, but if you're running high-volume MCP usage in an org with limited API allocation, monitor usage in **Setup → Company Information → API Requests, Last 24 Hours**.

## Next Step

Proceed to [Configuring an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App).
