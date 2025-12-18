To enable this beta, follow these steps as an administrative user with the Customize Application permission.

* From Setup, in the Quick Find box, enter `User Interface`, and then select **User Interface**.
* On the User Interface page, select Enable MCP Service (Beta).
    * Note: Selecting this item asserts that you accept the Beta Services Terms provided at the [Agreements and Terms](https://www.salesforce.com/company/legal/agreements).
* To enable the Salesforce Hosted MCP Servers beta in a scratch org, first create the org with the `SalesforceHostedMCP` feature. See [Scratch Org Features](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs_def_file_config_values.htm).
    * Note: testing the MCP server requires an External Client App, which cannot be created in a scratch org. (See [this information](https://github.com/forcedotcom/mcp-hosted/wiki/Create-an-External-Client-App#create-an-external-client-app) for more details.) At this time, testing in a developer edition org or sandbox is recommended.

Using the MCP server makes API calls to your org. Bear in mind that API usage counts against your org’s API quota.

## Next Step
Next, you will [create an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Create-an-External-Client-App).