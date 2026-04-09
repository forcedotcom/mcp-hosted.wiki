# Architecture and Patterns

> This page is an outline of topics we plan to cover in depth. Content will be added incrementally based on community questions and real-world patterns. If you have a question about any of these topics, [open an issue](https://github.com/forcedotcom/mcp-hosted/issues).

---

## 1. Standard vs Custom Servers

### What Ships Out of the Box
- Standard servers organized by product area: Platform (SObject CRUD), Analytics (Tableau Next), Marketing (Data Cloud SQL), Industries (Revenue Cloud, etc.)
- Each standard server exposes a fixed set of tools defined by the owning team — not editable by administrators
- See the [official servers reference](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/servers-reference.html) for the complete list

### Decision Tree: Do I Need a Custom Server?
- **You need tools from multiple product areas in one URL** — Standard servers are scoped to a single product area. If you want SObject queries and Tableau analytics in one connection, you need a custom server.
- **You need custom tools** — Apex Invocable Actions, Flows, API Catalog endpoints, or Named Queries as MCP tools require a custom server.
- **You need to restrict the tool surface area** — Standard servers expose all their tools to every user. If you want a subset (e.g., only read operations plus one specific write tool), a custom server lets you curate exactly what's available.
- **You want persona-specific tool sets** — Different user groups (sales, support, admin) may need different tools. Custom servers let you create persona-based configurations.

---

## 2. Tool Curation Strategy

### Why Fewer Tools = Better Agent Behavior
- LLMs have limited context windows; every tool description consumes tokens
- Tool selection accuracy degrades as the number of available tools increases — the agent may pick the wrong tool or struggle to distinguish between similar options
- The "buffet and plate" model: standard servers are the buffet (everything available); custom servers let you plate a curated meal. See the [official custom servers documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html) for this concept.

### Graduating from Read-Only to Read-Write
- **Start:** `platform/sobject-reads` — zero risk, good for building confidence and evaluating agent capabilities
- **Next:** `platform/sobject-all` or a custom server with selected write tools — introduces controlled write access
- **Advanced:** Custom tools with business logic constraints (Apex, Flows, Named Queries) — gives you precise control over what operations are possible

### Prompt Templates
- Available in `platform/sobject-all` (e.g., Account Review Briefing, Revenue Reconciliation Analysis)
- Currently supported in Claude and Cursor
- Useful for guiding LLM behavior with structured starting points and org-specific context
- See [official prompt templates documentation](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/using-prompt-templates.html)

---

## 3. Multi-Client Governance

### One ECA Per Client
- **Auditability:** Separate usage tracking per client — understand how Claude is being used vs. Cursor vs. ChatGPT
- **Policy control:** Different profiles and permission sets per ECA — restrict which users can authenticate through which clients
- **Revocation:** Disable access for a specific client without affecting others
- See [Configuring an External Client App](https://github.com/forcedotcom/mcp-hosted/wiki/Configuring-an-External-Client-App#one-eca-per-client) for rationale

### Scenario: Different Teams, Different Access
- IT team → Cursor ECA → `platform/sobject-all` (full access for development)
- Sales reps → Claude ECA → custom server with read + specific write tools
- Support agents → ChatGPT ECA → `platform/sobject-reads` (read-only)
- Each ECA linked to the appropriate profile or permission set

### Naming Conventions
- Suggested: `{client}-{purpose}` (e.g., `Claude-SalesTeam`, `Cursor-DevOps`)
- Include the target server or persona in the name for at-a-glance understanding
- Consistent naming helps when reviewing access in Setup

---

## 4. Server Composition Patterns

### Single Server vs Multi-Server
- **Single server:** Simpler to manage, one URL per client, all tools in one place
- **Multi-server:** Better isolation, different permission boundaries, clearer separation of concerns
- **When to combine:** Tools are used together in a single workflow (e.g., query + update in one conversation)
- **When to separate:** Different trust levels, different user groups, or tools that shouldn't be mixed (e.g., production data tools vs. metadata tools)

### Persona-Based Design
- `sales-rep-tools`: sobject-reads + specific opportunity update tools + account context
- `admin-tools`: full sobject-all + metadata tools + user management
- `support-agent`: read-only + case-specific update tools
- Think about what the *person* needs, not what the *platform* can do

### Versioning Considerations
- Standard servers evolve with Salesforce releases — new tools may appear, descriptions may improve
- Custom server tool sets are admin-managed — they don't change unless you change them
- Plan for periodic review: are the right tools still exposed? Are new capabilities available?

---

## 5. Custom Tool Implementation

### Decision Matrix

| Approach | Complexity | Owner | Reusability | Best For |
|----------|------------|-------|-------------|----------|
| Named Queries | Low | Admin | High | Controlled, predefined read access |
| Flows | Medium | Admin | High | Declarative multi-step business logic |
| Apex Invocable Actions | Medium-High | Developer | High | Reusable custom logic, external callouts |
| Apex REST | High | Developer | Medium | Complex request/response handling |
| API Catalog | Varies | Both | High | Exposing existing REST endpoints as tools |

### When to Use Each
- **Named Queries** — When you want admin-controlled, predefined SOQL queries exposed as tools. Like stored procedures. No code required.
- **Flows** — When you need declarative, multi-step business logic that admins can maintain. Good for processes with approvals, branching, or multiple record operations.
- **Apex Invocable Actions** — When you need custom server-side logic. Good for complex calculations, external API calls, or operations that span multiple objects with specific business rules.
- **Apex REST** — When you need full control over the HTTP request and response. Most flexible, most complex.
- **API Catalog** — When you have existing REST API endpoints (Salesforce or custom) that you want to expose as MCP tools without writing new code.

### Links to Official Documentation
- [Custom Servers](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html)
- [Flows as Tools](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/flows.html)
- [Invocable Actions as Tools](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/invocable-actions.html)
- [API Catalog as Tools](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/api-catalog.html)
