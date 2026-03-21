> **Note**: the following is a list of available Tools in different MCP Servers that are part of the beta release as of this writing. This list changes frequently as the disparate product teams prepare and refine their offerings.

## How Server URLs Work

All MCP server URLs follow this pattern:

```
https://api.salesforce.com/platform/mcp/v1-beta.2/{SERVER-NAME}
```

For **sandbox and scratch orgs**, add `/sandbox/` before the server name:

```
https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/{SERVER-NAME}
```

Server names are organized by product area (e.g., `platform/`, `analytics/`, `industries/`, `marketing/`).

---

## Platform

Core Salesforce platform capabilities — sObject CRUD, SOQL/SOSL queries, schema discovery, and developer tooling.

### platform/sobject-all

Full read, create, update, and delete access to Salesforce objects.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/platform/sobject-all` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/platform/sobject-all` |

| Tool | Description |
|------|-------------|
| `describe_global` | List all sObjects accessible to the current user |
| `describe_sobject` | Get the schema for a specific sObject (fields, types, relationships) |
| `soql_query` | Execute a SOQL query |
| `find` | Execute a SOSL search across multiple objects |
| `get_user_info` | Get the current user's identity and context |
| `list_recent_sobject_records` | List recently viewed records for an sObject |
| `get_related_records` | Retrieve related records via relationship traversal (multi-level) |
| `create_sobject_record` | Create a record |
| `update_sobject_record` | Update a record |
| `update_related_record` | Update a related record via relationship traversal |
| `delete_sobject_record` | Delete a record |
| `delete_related_record` | Delete a related record via relationship traversal |

### platform/sobject-reads

Read-only subset of sobject-all. Safe for broad access — no create, update, or delete.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/platform/sobject-reads` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/platform/sobject-reads` |

| Tool | Description |
|------|-------------|
| `describe_global` | List all sObjects accessible to the current user |
| `describe_sobject` | Get the schema for a specific sObject (fields, types, relationships) |
| `soql_query` | Execute a SOQL query |
| `find` | Execute a SOSL search across multiple objects |
| `get_user_info` | Get the current user's identity and context |
| `list_recent_sobject_records` | List recently viewed records for an sObject |
| `get_related_records` | Retrieve related records via relationship traversal (multi-level) |

### platform/sobject-mutations

Create and update access (no delete).

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/platform/sobject-mutations` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/platform/sobject-mutations` |

| Tool | Description |
|------|-------------|
| `describe_global` | List all sObjects accessible to the current user |
| `describe_sobject` | Get the schema for a specific sObject (fields, types, relationships) |
| `soql_query` | Execute a SOQL query |
| `find` | Execute a SOSL search across multiple objects |
| `create_sobject_record` | Create a record |
| `update_sobject_record` | Update a record |
| `update_related_record` | Update a related record via relationship traversal |

### platform/sobject-deletes

Delete access only. Higher risk, and intended for use for specific workflows that require record deletion.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/platform/sobject-deletes` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/platform/sobject-deletes` |

| Tool | Description |
|------|-------------|
| `describe_global` | List all sObjects accessible to the current user |
| `describe_sobject` | Get the schema for a specific sObject (fields, types, relationships) |
| `soql_query` | Execute a SOQL query |
| `find` | Execute a SOSL search across multiple objects |
| `delete_sobject_record` | Delete a record |
| `delete_related_record` | Delete a related record via relationship traversal |

### platform/salesforce-api-context

Contextual information about Salesforce metadata and API types — useful for developers building against Salesforce APIs.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/platform/salesforce-api-context` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/platform/salesforce-api-context` |

| Tool | Description |
|------|-------------|
| `get_metadata_api_context` | Provides contextual information about Salesforce metadata types to help generate accurate metadata files (field definitions, valid values, constraints, examples) |
| `get_data_and_tooling_api_context` | Provides contextual information about Salesforce tooling and data API types to help generate accurate API interactions |

---

## Analytics

Tableau and analytics capabilities.

### analytics/tableau-next

Semantic models, dashboards, visualizations, and natural-language data analysis via Tableau Next.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/analytics/tableau-next` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/analytics/tableau-next` |

| Tool | Description |
|------|-------------|
| `analyze_data` | Execute a natural-language question via the Analytics Agent against a target semantic model |
| `get_dashboard` | Retrieve a single dashboard |
| `get_semantic_model` | Retrieve the profile of a single semantic model, including business preferences |
| `get_semantic_model_logical_view` | Retrieve the structure of a single logical view |
| `get_semantic_model_metric` | Retrieve the full definition of a single metric/KPI |
| `get_visualization` | Retrieve a single visualization |
| `list_dashboards` | Enumerate Tableau Next dashboards (metadata only) for discovery and selection |
| `list_semantic_model_calculated_dimensions` | List calculated dimensions (user-defined expressions yielding categorical/date/text) in a semantic model |
| `list_semantic_model_calculated_measures` | List calculated measures (user-defined numeric expressions/aggregations) in a semantic model |
| `list_semantic_model_data_objects` | List data objects/entities defined in a semantic model |
| `list_semantic_model_dimensions` | List dimensions for a specific data object (categorical/date/text fields for grouping/slicing) |
| `list_semantic_model_measures` | List measures for a specific data object (numeric fields for aggregation) |
| `list_semantic_model_metrics` | List business metrics/KPIs defined in a semantic model |
| `list_semantic_model_relationships` | List relationships between data objects in a semantic model |
| `list_semantic_models` | Enumerate semantic models available to the caller |
| `list_visualizations` | Enumerate visualizations/worksheets (metadata only) across Tableau Next |
| `list_workspace_assets` | List assets contained in a specific workspace |
| `list_workspaces` | Enumerate workspaces or fetch one by id |
| `search_assets` | Search for assets using a keyword and optional type filter |

---

## Marketing

Data Cloud and marketing data capabilities.

### marketing/data-cloud-queries

Query Data Cloud entities using SQL.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/marketing/data-cloud-queries` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/marketing/data-cloud-queries` |

| Tool | Description |
|------|-------------|
| `get_dc_metadata` | Query the metadata API to list all entities in the dataspace |
| `post_dc_query_sql` | Execute a Data Cloud SQL query, returning the first chunk of data and metadata |

---

## Industries

Industry-specific cloud capabilities.

### industries/revenue-cloud

Revenue Lifecycle Management — quoting, ordering, configuration, and asset management.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/industries/revenue-cloud` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/industries/revenue-cloud` |

| Tool | Description |
|------|-------------|
| `describe_global` | List all sObjects accessible to the current user |
| `describe_sobject` | Get the schema for a specific sObject (fields, types, relationships) |
| `soql_query` | Execute a SOQL query |
| `find` | Execute a SOSL search across multiple objects |
| `load-instance` | Load Configuration Instance API |
| `add-nodes` | Add Nodes Configurator API |
| `update-nodes` | Update Nodes Configurator API |
| `delete-nodes` | Delete Nodes Configurator API |
| `place_sales_transaction` | Create or Update RLM Quote or Order |
| `create_order_from_quote` | Create an Order from Quote |
| `create_or_update_asset_from_order` | Create or Update Assets from Order |
| `amend` | Amend Asset API |
| `renew` | Renew Asset API |
| `cancel` | Cancel Asset API |

### industries/pricing-ngp

Next-generation pricing engine.

| URL | |
|-----|---|
| **Developer org** | `https://api.salesforce.com/platform/mcp/v1-beta.2/industries/pricing-ngp` |
| **Sandbox / Scratch** | `https://api.salesforce.com/platform/mcp/v1-beta.2/sandbox/industries/pricing-ngp` |

| Tool | Description |
|------|-------------|
| `get_price` | Perform pricing using input data mapped to a pricing context and procedure |
