# Salesforce Hosted MCP Servers — Community Wiki

## What This Wiki Is (and Isn't)

Think of this wiki as the “director’s commentary” for Salesforce's hosted MCP servers. It provides opinionated guidance, advanced patterns, and community tips that complement the official documentation. Where we touch on topics that the official docs also cover, we add extra context explaining *why* something matters — just like the director's commentary on a DVD. The official docs will tell you what to do; where possible, this wiki tells you why we made the choices we made, and what we’ve learned from working with customers and partners along the way.

This is **not** the definitive setup or developer guide. If you’re looking for step-by-step instructions, start with the official docs (linked below).
## Where to Find Documentation

We’ve grouped the documentation into three layers, each with a distinct purpose:

- **[Help & Training](https://help.salesforce.com/s/articleView?id=platform.api_catalog_manage_mcp_servers.htm)** (help.salesforce.com) — Teaches you to drive the car. Admin setup, point-and-click configuration, enabling and managing servers.

  ![Getting started — learning to drive](images/getting-started.png)

- **[Developer Docs](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)** (developer.salesforce.com) — The owner's manual. Technical reference, authentication details, client setup, server and tool reference, troubleshooting.

  ![Developer docs — the owner's manual](images/administration.png)

- **This Wiki** (GitHub) — The mechanic's forum. Opinionated guidance, advanced patterns, community tips, and candid discussion of rationale and trade-offs. The repo also offers Issues so you can share your feature ideas and suggestions for documentation improvements.

  ![Community wiki — the mechanic's forum](images/advanced-development.png)

For a deeper explanation of this model and a table mapping common questions to the right source, see [Where to Find Documentation](https://github.com/forcedotcom/mcp-hosted/wiki/Where-to-Find-Documentation).

## Getting Started

The following steps aren’t strictly sequential — you can handle prerequisites as you encounter them — but this is a logical order:

- **Confirm your org is eligible** — [Confirming Availability](https://github.com/forcedotcom/mcp-hosted/wiki/Confirming-Availability) (wiki) explains editions, activation, and edge cases
- **Configure an External Client App** — [Official setup guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/create-external-client-app.html) for step-by-step; [Configuring an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App) (wiki) for the *why* behind each setting
- **Activate MCP servers** — [Official guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/activate-mcp-servers.html) covers per-server activation in Setup
- **Connect your MCP client** — [Official client connection overview](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html) for per-client setup; [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client) (wiki) for URL patterns, terminology, and tips
- **Test your connection** — [Testing and Evaluating Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Evaluating-Your-MCP-Client) (wiki) covers validation, agent effectiveness, and rollout guidance

## Table of Contents

### Getting Started
- [Quick Start Guide](https://github.com/forcedotcom/mcp-hosted/wiki/Quick-Start-Guide) — Fastest path from zero to working connection
- [Confirming Availability](https://github.com/forcedotcom/mcp-hosted/wiki/Confirming-Availability) — Org eligibility and server activation
- [Configuring an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App) — Deep dive on authentication settings and rationale
- [Connecting Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Connecting-Your-MCP-Client) — Client setup, URL patterns, and My Domain
### Testing & Debugging
- [Testing and Evaluating Your MCP Client](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Evaluating-Your-MCP-Client) — Validation, agent effectiveness, and incremental rollout
- [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) — Direct tool testing, debugging checklist, and response interpretation
### Security & Governance
- [Security and Permissions](https://github.com/forcedotcom/mcp-hosted/wiki/Security-and-Permissions) — Permission strategies, MCP gateways, and the philosophy behind our approach
### Reference & Community
- [FAQ](https://github.com/forcedotcom/mcp-hosted/wiki/FAQ) — Common questions and quick answers
- [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations) — Current constraints and workarounds
- [Client Tips and Troubleshooting](https://github.com/forcedotcom/mcp-hosted/wiki/Client-Tips-and-Troubleshooting) — Per-client tips and the "is it the client or the server?" workflow
- [Architecture and Patterns](https://github.com/forcedotcom/mcp-hosted/wiki/Architecture-and-Patterns) — Decision frameworks for server design and tool curation
- [Where to Find Documentation](https://github.com/forcedotcom/mcp-hosted/wiki/Where-to-Find-Documentation) — Three-source model explained
