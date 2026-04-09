# Testing and Evaluating Your MCP Client

Once your MCP client is connected and authenticated, the natural impulse is to start asking it questions. That's the right instinct — but there's a difference between confirming the connection works and understanding how to get real value from it. This page covers both.

## Validating Connectivity

Start with a simple prompt that exercises standard Salesforce objects. Most LLMs are well-trained on common Salesforce constructs like Accounts, Contacts, Leads, and Opportunities, so these tend to work reliably out of the box.

Try something like:

```plaintext
tell me some basic information about the Abbott Insurance account
```

(Substitute an account name that exists in your org.)

Here's how the chatbot might respond:

---

Here's some **basic information about the Abbott Insurance account** based on the Salesforce data available to you:

### Account Overview

* **Name:** Abbott Insurance
* **Industry:** Insurance
* **Type:** Customer - Direct
* **Website:** [https://www.abbott-ins.com/](https://www.abbott-ins.com/)
* **Phone:** (847) 694-4800

If you'd like, I can also help you:

* Pull related contacts or opportunities
* Summarize recent activities on the account
* Analyze whitespace / growth opportunities

---

Other good validation prompts:

- "How many open opportunities do I have?"
- "List my recent cases"
- "Describe the Lead object"

If these work, your authentication, permissions, and server connection are all functioning correctly. If they don't, see [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) to isolate whether the issue is the MCP server or the client.

## Planning for Agent Effectiveness

### What LLMs Know (and Don't Know)

Popular LLMs are sufficiently trained on common Salesforce objects and APIs. They can write SOQL, navigate object relationships, and interact with standard fields reliably. The simple validation prompts above work well because the LLM already understands what an Account or Opportunity is.

What these models have **no way to know** is the specifics of your org:

- Your custom objects and fields
- Your business processes and workflows
- Company-specific jargon and terminology
- Internal policies about how data should be handled

The MCP server provides tools like `describeSobject` and `getObjectSchema` that project your org's data model to the LLM at runtime. But the quality of that projection depends heavily on your metadata. **Field labels and descriptions are the primary input** the LLM uses to understand your org. If your custom fields have cryptic API names and no descriptions, the agent will struggle. Investing in clear, descriptive metadata pays dividends across every MCP interaction.

Some MCP clients support constructs like "skills" or system prompts that can wrap MCP tools with additional context — company glossaries, process documentation, or persona-specific instructions. Whether that's practical depends on the specific client and your use case. Evaluate on a case-by-case basis.

### Incremental Rollout

We recommend an incremental approach. Customers who jump straight to full read-write access with a large user base tend to encounter more friction than those who build confidence gradually.

**1. Experiment in a sandbox**

Start with `platform/sobject-reads` in a sandbox or Developer Edition org. This is completely risk-free — no data can be modified. Use Postman alongside your chosen client to isolate server behavior from LLM interpretation. Build a sense for which prompts work well and which need refinement.

**2. Early adopter group**

Roll out to a small group of power users — people who understand your data model and can evaluate whether the agent's responses are accurate and useful. A read-only server with a chatbot interface is low-hanging fruit that many users find immediately valuable for data exploration and ad-hoc queries.

**3. Expand to read-write**

Once confidence is built, consider `platform/sobject-all` or a custom server with selected write capabilities. Custom tools — backed by [Named Queries](https://help.salesforce.com/s/articleView?id=sf.named_queries.htm), Flows, or Apex — can constrain what the agent can modify, giving you precise control over which operations are available. This is often preferable to exposing the full `sobject-all` tool set.

**4. Broader transformation**

For use cases that involve more dramatic changes to how teams work — restructuring workflows around AI-assisted processes, replacing manual data entry with agent-driven updates — invest in thorough change management planning. Consider working with a system integration partner to map out a roadmap of AI-based productivity enhancements. The technology is ready; the organizational readiness is often what determines success.

## Next Steps

- [Testing and Debugging with Postman](https://github.com/forcedotcom/mcp-hosted/wiki/Testing-and-Debugging-with-Postman) — for deeper debugging and direct tool testing
- [Security and Permissions](https://github.com/forcedotcom/mcp-hosted/wiki/Security-and-Permissions) — for governance guidance and strategies to dial back permissions
- [Official servers reference](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/servers-reference.html) — for the full list of available servers and tools
