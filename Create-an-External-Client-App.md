## Introduction

Your Salesforce org will use an External Client App to register and enable third-party applications to integrate with your org using APIs and security controls.

> **Note**: an External Client App must be used to connect an MCP client to a Salesforce org. Do not attempt to use Connected Apps; they are a legacy construct that do not work and will not be supported. External Client Apps represent the [modern evolution of Connected Apps](https://help.salesforce.com/s/articleView?id=sf.connected_apps_and_external_client_apps_features.htm&type=5).

## Create an External Client App

> **Note**: as of this writing, External Client Apps cannot be created in scratch orgs. To test in a scratch org, use the instructions below in a developer hub org to place the External Client App in a package, and install the package in the target scratch org.

1. From Setup, in the Quick Find box, enter external client, and then select **External Client App Manager**.
2. Click **New External Client App**.
3. Fill out the Basic Information section.
3. Expand the section labeled **API (Enable OAuth Settings)** and click the **Enable OAuth** checkbox.
4. In Callback URL, enter the applicable URL.
    1. Enter [https://oauth.pstmn.io/v1/callback](https://oauth.pstmn.io/v1/callback) to use Postman's MCP capability via HTTP (_not_ STDIO). If you happen to be using the web browser version of Postman, enter [https://oauth.pstmn.io/v1/browser-callback](https://oauth.pstmn.io/v1/browser-callback) instead. Consult Postman's documentation if you're unsure how to proceed.
    2. Enter [http://localhost:8080/oauth/callback](http://localhost:8080/oauth/callback) for a local installation of an MCP client like Cursor or Claude. This option is often used with developer tools.
    3. Enter [https://claude.ai/api/mcp/auth_callback](https://claude.ai/api/mcp/auth_callback) if you plan to use the web-based version of Claude.
    3. Enter [https://chatgpt.com/connector_platform_oauth_redirect](https://chatgpt.com/connector_platform_oauth_redirect) if you plan to use ChatGPT.
    5. For other clients, consult the provider’s documentation for the callback URL.
1. In OAuth Scopes, include the following:
    1. **Manage user data via APIs (api)**
    1. **Access the Salesforce API Platform (sfap_api)**
    1. **Perform requests at any time (refresh_token, offline_access)**
    1. **Access Einstein GPT services (einstein_gpt_api)**
    1. ℹ️ This step will change when this feature becomes generally available; a different OAuth scope will be required to use MCP. This transition will require some level of manual migration.
2. Under Security:
    1. Select **Issue JSON Web Token (JWT)-based access tokens for named users**. 
    2. Select **Require Proof Key for Code Exchange (PKCE) extension for Supported Authorization Flows**.
    3. Deselect all other options.
3. Click **Create**.
4. Click **Settings**, then click **Consumer Key and Secret** under OAuth Settings to get the consumer key.
Store the consumer key for later use.

> **⚠️ Note**: the External Client App may not be immediately available for use with your MCP client. Depending on your geographical location, it may need up to 30 minutes to become available and operational worldwide. (It’s similar to registering a new domain with DNS.)

## Next Step

Next, you will [log into your target org](https://github.com/forcedotcom/mcp-hosted/wiki/Log-Into-Your-Target-Org).

## Note on Dynamic Client Registration

Dynamic client registration in OAuth is a process that allows a client application to register with an OAuth 2.0 authorization server programmatically, rather than through a manual process. Such a process would create the External Client App when the first user attempted to connect, sidestepping the setup steps outlined above.

This can be useful in consumer applications, but is problematic in the enterprise. Salesforce admins need to retain control of which applications can access their org using APIs, so dynamic client registration is not supported. Given the security challenges, there are no plans on the roadmap to pursue this direction.

Some MCP clients may only be able to authenticate via dynamic client registration, and those are not supported. Work with the vendor of that client application to explore other options that maintain the trust required to interact with Salesforce. The other clients documented here illustrate a path forward.