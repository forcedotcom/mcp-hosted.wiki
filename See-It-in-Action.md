Everything up to this point has been plumbing — configuring apps, activating servers, testing with Postman. That's important work, but it's not why you're here.

The real payoff comes when you connect one of our MCP servers to an AI assistant like Claude or ChatGPT and start working with Salesforce conversationally. Here's a quick look at what that feels like.

## A Simple Query in Claude

In this clip, a user connects Claude to their Salesforce org and asks a plain-language question about their accounts. Behind the scenes, Claude calls MCP tools to query the data and returns a natural-language answer in a few seconds.

![Querying Salesforce from Claude via MCP](images/Claude-demo-sf-mcp-server-snippet-2026-04-10.gif)

That's the basic loop: ask a question, get an answer grounded in your live Salesforce data. But there’s a lot more we can do; here are some examples.

---

## Sales: Research an Account and Create an Opportunity

A seller asks their AI assistant about a key account — recent activity, open opportunities, key contacts. Then, based on what they learn, they create a new opportunity directly from the conversation. There’s no tab-switching or copy-pasting between screens.

[![Sales scenario — research and create](images/sales-demo-thumb.jpg)](https://www.youtube.com/watch?v=Jr4TwK_l-V8)

▶ **[Watch on YouTube](https://www.youtube.com/watch?v=Jr4TwK_l-V8)** (3 min)

---

## Service: Triage Open Cases and Escalate

A support lead reviews their open cases through a conversation, spots one that's been sitting too long, and escalates it — all without leaving the chat. This is the kind of workflow that used to require a list view, multiple clicks, and context-switching between records.

[![Service scenario — triage and escalate](images/service-demo-thumb.jpg)](https://www.youtube.com/watch?v=wfFYGE81S2k)

▶ **[Watch on YouTube](https://www.youtube.com/watch?v=wfFYGE81S2k)** (3 min)

---

## Use Your Imagination

Our host and MCP servers work with both standard and custom objects, so this is only limited by your imagination. You can also create custom tools to run specific business processes backed by Invocable Actions, Flows, and more. And this all happens in a secure manner; the AI doesn't have special access — it operates with the same security model as the person who authenticated.

That's the design principle behind hosted MCP servers: your AI assistant becomes a natural-language interface to the platform you've already configured, secured, and trusted.

## Ready to Try It?

If you've completed the [Quick Start Guide](https://github.com/forcedotcom/mcp-hosted/wiki/Quick-Start-Guide), you're only client connection away from trying your own use cases. Connect [Claude](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html), [ChatGPT](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/chatgpt.html), or [Cursor](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/cursor.html) and start asking questions about your data.
