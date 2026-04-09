# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Parent Project Context

This folder is part of the larger MCP project at `/mcp/`. See:
- `/mcp/CLAUDE.md` — Overall project context, terminology, architecture
- `/mcp/documentation/CLAUDE.md` — Doc strategy, priorities, and intake process

This wiki contains **customer-facing community content** — the "director's commentary" layer that complements official docs on developer.salesforce.com and help.salesforce.com. The parent folder handles doc strategy and tracking.

---

## Repository Overview

This is the **GitHub wiki repository** for the `forcedotcom/mcp-hosted` project. It contains community documentation for Salesforce's hosted MCP (Model Context Protocol) servers, providing opinionated guidance, advanced patterns, and deeper explanations that complement the official documentation.

## Three-Source Documentation Model

- **Help & Training** (help.salesforce.com) — Admin setup, point-and-click configuration
- **Developer Docs** (developer.salesforce.com) — Reference, auth, client setup, troubleshooting
- **This Wiki** (GitHub) — Patterns, community tips, director's commentary, candid rationale

The wiki should **not duplicate** what official docs cover. When touching the same topics, add extra commentary explaining *why* — think DVD director's commentary.

## Content Structure

### Getting Started
- **Home.md** — Documentation navigator, three-source model, table of contents
- **Quick-Start-Guide.md** — Fastest path from zero to working connection (under 1 page)
- **Confirming-Availability.md** — Org eligibility, server activation, scratch org considerations
- **Configuring-an-External-Client-App.md** — Deep dive on auth settings and rationale
- **Connecting-Your-MCP-Client.md** — Client setup, URL patterns, My Domain screenshots

### Testing & Debugging
- **Testing-and-Evaluating-Your-MCP-Client.md** — Validation, agent effectiveness, incremental rollout
- **Testing-and-Debugging-with-Postman.md** — Direct tool testing, debugging checklist

### Security & Governance
- **Security-and-Permissions.md** — Permission strategies, MCP gateways, human-at-the-wheel philosophy

### Reference & Community
- **FAQ.md** — Common questions and quick answers
- **Known-Limitations.md** — Current constraints and workarounds
- **Client-Tips-and-Troubleshooting.md** — Per-client tips
- **Architecture-and-Patterns.md** — Decision frameworks (outline stage)
- **Where-to-Find-Documentation.md** — Three-source model explained

### Technical Deep Dives
- **writeup-sandbox-urls.md** — Technical rationale for URL path-based routing

Images are stored in the `images/` directory.

## Key Technical Details

- **MCP Server URL patterns**:
  - Production/DE orgs: `https://api.salesforce.com/platform/mcp/v1/<SERVER-NAME>`
  - Sandbox/scratch orgs: `https://api.salesforce.com/platform/mcp/v1/sandbox/<SERVER-NAME>`
  - My Domain variant: `https://api.salesforce.com/platform/mcp/v1/d/{mydomainname}/.../<SERVER-NAME>`
- Authentication uses OAuth 2.0 with PKCE
- Required OAuth scopes: `mcp_api refresh_token`
- External Client Apps (not Connected Apps) are required for MCP authentication

## URL Routing Architecture

The URL path segments serve as routing signals:

- No `/sandbox/` in path → redirect to `login.salesforce.com`
- `/sandbox/` in path → redirect to `test.salesforce.com`
- `/d/{mydomainname}/` in path → redirect to the org's My Domain login URL

**Why the URL path?** The MCP server only has the URL to determine where to route authentication. URL query parameters don't work for this purpose, so the path is the only mechanism available.

**My Domain** is now supported (not just future). Orgs that mandate My Domain login (blocking `login.salesforce.com`) require the `/d/` URL variant.

**Experience Cloud** (branded portals with custom domains) is not yet supported in MCP URLs.

## Editing Guidelines

- All internal links use full GitHub wiki URLs (e.g., `https://github.com/forcedotcom/mcp-hosted/wiki/Page-Name`)
- Tone should be professional but opinionated — this is the "mechanic's forum," not the owner's manual
- Link heavily to official docs rather than duplicating setup steps
- When the wiki touches on a topic official docs also cover, add the *why* — rationale, trade-offs, candid context

---

## Git Workflow

This is a **separate git repository** (the wiki has its own repo distinct from the main codebase).

**To push changes:**
```bash
git add .
git commit -m "Description of changes"
git push
```

Changes pushed here appear **immediately** on the GitHub wiki at https://github.com/forcedotcom/mcp-hosted/wiki.

**Note:** This folder is nested inside the parent `/mcp/` project but is tracked by its own git history. The parent project's `.gitignore` should exclude this folder to avoid confusion.
