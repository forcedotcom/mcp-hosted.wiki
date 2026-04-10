# Client Tips and Troubleshooting

## Is It the Client or the Server?

This is always the first question when something isn't working. The answer determines where to look.

**Test with Postman first.** Postman removes the LLM from the equation entirely — you send structured tool calls and see raw responses. If a tool works in Postman but not in your preferred client, the issue is client-specific. If it doesn't work in Postman either, the issue is authentication, permissions, or server configuration.

See [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) for a detailed debugging workflow.

## Official Troubleshooting

For formal resolution paths — connection issues, authentication failures, execution errors, and contacting support — see the [official troubleshooting documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/troubleshooting-overview.html).

The tips below supplement the official docs with community-observed patterns specific to each client.

## Client-Specific Tips

### Cursor

- **Restart frequently.** If the MCP connection seems stuck or tools aren't appearing, quit and restart Cursor. Force quit if necessary — Cursor's MCP process can sometimes hang.
- **Toggle the server.** In Cursor's MCP Servers settings, toggle the server off and back on, waiting a minute or two between each toggle.
- **Check the redirect URI.** Cursor requires `cursor://anysphere.cursor-mcp/oauth/callback` in your External Client App. This is different from the callback URLs used by other clients.
- **Prompt templates work.** If you're using `platform/sobject-all`, Cursor supports prompt templates for structured starting points.
- [Salesforce setup guide for Cursor](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/cursor.html)

### Claude

- **Manage connectors** in **Admin Settings → Connectors**. Each connector represents one MCP server connection.
- **Configure tool permissions.** After connecting, click **Configure** to adjust which tools are available. This is useful if you want to disable specific tools without switching to a different server.
- **Web vs. Desktop callback URLs differ.** Claude web uses `https://claude.ai/api/mcp/auth_callback`. Claude Desktop uses a localhost callback. Make sure the correct URL is in your ECA.
- **Prompt templates work.** If you're using `platform/sobject-all`, Claude supports prompt templates.
- [Salesforce setup guide for Claude](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html)

### ChatGPT

- **Developer mode required.** MCP server support in ChatGPT is currently available through their developer mode.
- **Terminology differs.** OpenAI uses terms like "connector" and "app" — these map to MCP server connections. Don't be confused by the naming.
- **Check the callback URL.** ChatGPT's callback URL may change between releases. Check ChatGPT's Advanced settings for the current value and ensure it's in your ECA.
- [Salesforce setup guide for ChatGPT](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/chatgpt.html)

### Postman

- **Use HTTP mode**, not STDIO. When creating an MCP request in Postman, switch the dropdown from STDIO to HTTP.
- **Check "Authorize using browser."** This checkbox must be enabled for the OAuth flow to work.
- **Token expiry.** If your session stops working, click "Get New Access Token" to refresh. Tokens expire after a set period.
- **Desktop vs. web callback URLs.** Desktop Postman uses `https://oauth.pstmn.io/v1/callback`; web Postman uses `https://oauth.pstmn.io/v1/browser-callback`. Make sure the right one is in your ECA.
- See [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) for a comprehensive debugging guide.

## General Tips

- **Switching between orgs?** Clear or refresh your OAuth tokens. Tokens from one org won't work with another.
- **Server not responding?** Check that the correct server is toggled on in **Setup → API Catalog → MCP Servers**. Activation can take up to 2 minutes.
- **Permission errors?** Verify your user has the correct profile or permission set to use the External Client App. ECAs can be [restricted to specific profiles](https://help.salesforce.com/s/articleView?id=xcloud.preauth_user_app_access_through_eca.htm&type=5).
- **New ECA not working?** Propagation takes up to 30 minutes. See [Known Limitations](https://github.com/forcedotcom/mcp-hosted/wiki/Known-Limitations).
