# Introduction

Connecting an external MCP client to the Salesforce hosted MCP server requires creating an External Client App in the target org. External Client Apps are the [modern evolution of Connected Apps](https://help.salesforce.com/s/articleView?id=sf.connected_apps_and_external_client_apps_features.htm&type=5), purpose-built for secure integrations with future-ready packaging. While Connected Apps were designed to reduce friction during setup, ECAs provide a cleaner, org-scoped framework with better governance, packaging alignment, and security boundaries.

## Key Advantages of External Client Apps

* Built for **Second Generation Packaging (2GP) and modular deployment
* Scoped access replaces globally visible Connected Apps
* Clear separation of developer vs admin control surfaces
* Modern security model

> **Note**: you need to create an External Client App to connect an MCP client. Connected Apps do not and will not work.

# Create an External Client App

External client apps enable third-party applications to integrate with Salesforce using APIs and security protocols.

1. From Setup, in the Quick Find box, enter external client, and then select **External Client App Manager**.
2. Click **New External Client App**.
3. Fill out the Basic Information section.
4. In Callback URL, enter the applicable URL.
    - Enter [http://localhost:8080/oauth/callback](http://localhost:8080/oauth/callback) for a local installation of Claude or Cursor.
    - Enter [https://claude.ai/api/mcp/auth_callback](https://claude.ai/api/mcp/auth_callback) for the web-based version of Claude.

    For other clients, consult the provider’s documentation for the callback URL.

1. In OAuth Scopes, add the **Manage user data via APIs (api)**, **Access the Salesforce API Platform (sfap_api)** and **Perform requests at any time (refresh_token, offline_access)** scopes. If you’re using prompt templates, add the **Access Einstein GPT services (einstein_gpt_api)** scope.
2. Under Security:
    1. Select **Issue JSON Web Token (JWT)-based access tokens for named users**.
    2. Select **Require Proof Key for Code Exchange (PKCE) extension for Supported Authorization Flows**.
    3. Deselect all other options.
3. Click **Create**.
4. Click **Settings**, then click **Consumer Key and Secret** under OAuth Settings to get the consumer key.
Store the consumer key for later use.

