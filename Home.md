## Overview of Setup

Connecting your MCP client to the hosted MCP server is a multi-step process:

1. Create an External Client App: this prepares the target org to accept API requests from your MCP client.
2. Log Into Your Target Org: to help the MCP client authenticate against your target org successfully, it’s best to log out of all other orgs and log into the target org—_before_ you attempt to configure and connect your MCP client.
3. Configure an MCP Client: with the org ready, you’ll configure the MCP client and connect it to the org in question.
4. Test Your MCP Client: try the client’s chatbot capabilities to interact with your org in natural language.

## Enable the Beta
To enable this beta, follow these steps as an administrative user with the Customize Application permission.

* From Setup, in the Quick Find box, enter `User Interface`, and then select **User Interface**.
* On the User Interface page, select Enable MCP Service (Beta).
    * Note: Selecting this item asserts that you accept the Beta Services Terms provided at the [Agreements and Terms](https://www.salesforce.com/company/legal/agreements).
* To enable the Salesforce Hosted MCP Servers beta in a scratch org, first create the org with the `SalesforceHostedMCP` feature. See [Scratch Org Features](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs_def_file_config_values.htm).

With this feature, you’ll make API calls to your org. API usage counts against your org’s API quota.

