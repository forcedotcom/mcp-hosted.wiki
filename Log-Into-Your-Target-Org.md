When you configure your MCP client and initiate its authentication, it will open a web browser to authenticate into your org via OAuth. To prepare for this, additional steps are sometimes needed for the authentication to succeed. Since the MCP spec does not have special provisions for systems like Salesforce with multiple tenants, we recommend the following steps:

1. Log out of _all_ other Salesforce orgs.
2. Using your default browser, log into the org that you want to access from your MCP client.
    1. This should be the org in which you created the External Client App in the previous section.
3. Keep the browser open, since the MCP client will open a new tab in that browser window in a later step.

### Next Step

Next, you will [configure your MCP client](https://github.com/forcedotcom/mcp-hosted/wiki/Configure-Your-MCP-Client).