---
name: cold-email-agent-tools
description: >-
  Cold Email Tools for AI Agents (APIs, MCPs & Skills). 30 cold email tools your AI agent can plug into, each with an API, MCP server or skill: research, email finding, inboxes, sending and CRM. Use when an AI agent needs tools for cold email: researching accounts, finding and verifying emails, setting up inboxes, sending sequences, handling replies or syncing a CRM. Lists 30 tools that have an API, an MCP server or an agent skill, with docs links.
source: https://sujanpatel.com/ai-resources/cold-email-agent-tools/
---
# Cold email tools for AI agents

Every tool below has an API, an MCP server or an agent skill, checked on the tool's own site or docs in December 2026. Tools change fast: open the docs link before you wire one in.

## Steps

1. Ask the owner for the goal, the target customer and the sending domain. Never invent numbers or results.
2. Pick one tool per job below. Prefer an MCP server if your agent supports MCP. Otherwise use the API with the key in an environment variable. Skills are copied into your agent's skills folder.
3. Run in this order: research the account, find the email, verify it, write the email, send it, handle replies, log to the CRM.
4. Verify every email address before it goes into a sequence.
5. Show the owner every draft and get an OK before anything is sent. Never send on your own.

## How to plug one in

- **MCP server:** add the server URL in your MCP client. In Claude Code: `claude mcp add --transport http <name> <url>`. Example: `claude mcp add --transport http mailshake https://api.mailshake.com/mcp`
- **API:** give the agent the API key as an environment variable and the docs link.
- **Skill:** copy the skill file into your agent's skills folder.

## The tools

### Research & scraping

1. **Firecrawl** (API, MCP server): Turns any site into clean text for your agent. Site: https://firecrawl.dev  Docs: https://docs.firecrawl.dev/mcp-server
2. **Exa** (API, MCP server): Search built for AI, good for finding companies. Site: https://exa.ai  Docs: https://exa.ai/docs/get-started/exa-mcp
3. **Tavily** (API, MCP server): Quick web search your agent can call. Site: https://tavily.com  Docs: https://docs.tavily.com/documentation/mcp
4. **Apify** (API, MCP server): Ready-made scrapers for LinkedIn, Maps and more. Site: https://apify.com  Docs: https://docs.apify.com/mcp
5. **Browserbase** (API, MCP server): A real browser your agent can drive. Site: https://www.browserbase.com  Docs: https://docs.browserbase.com/integrations/mcp/introduction

### Find & verify emails

6. **VoilaNorbert** (API): Finds anyone's work email. Site: https://www.voilanorbert.com  Docs: https://api.voilanorbert.com/2018-01-08/
7. **Hunter** (API, MCP server): Email finder with its own MCP. Site: https://hunter.io  Docs: https://hunter.io/mcp
8. **Prospeo** (API, MCP server): Emails and mobiles, MCP included. Site: https://prospeo.io  Docs: https://prospeo.io/api-docs
9. **ZeroBounce** (API): Checks emails before you send. Site: https://www.zerobounce.net  Docs: https://www.zerobounce.net/docs/api-dashboard/api-endpoints
10. **MillionVerifier** (API): Cheap bulk email checks. Site: https://www.millionverifier.com  Docs: https://www.millionverifier.com/services/email-verifier-api/

### Enrichment & data

11. **Apollo** (API, MCP server): Contacts and companies, has an MCP. Site: https://www.apollo.io  Docs: https://docs.apollo.io/
12. **Clay** (API, MCP server): Pulls from 200+ data sources. Site: https://www.clay.com  Docs: https://www.clay.com/mcp
13. **People Data Labs** (API): Raw people and company data. Site: https://www.peopledatalabs.com  Docs: https://docs.peopledatalabs.com/docs/intro
14. **Crustdata** (API, MCP server): Live company and hiring signals. Site: https://crustdata.com  Docs: https://docs.crustdata.com/for-agents/mcp

### Inboxes & deliverability

15. **Sendwaves** (API, MCP server): Sets up inboxes, DNS and warmup for you. Site: https://sendwaves.com  Docs: https://sendwaves.com/agents/
16. **MailReach** (API, MCP server): Warmup and inbox placement tests. Site: https://www.mailreach.co  Docs: https://docs.mailreach.co/
17. **AgentMail** (API, MCP server, Skill): Email inboxes made for agents. Site: https://www.agentmail.to  Docs: https://docs.agentmail.to/integrations/mcp
18. **Inkbox** (API, MCP server, Skill): Email, phone and texting for agents. Site: https://inkbox.ai  Docs: https://inkbox.ai/docs/get-started/introduction

### Sending & sequences

19. **Mailshake** (API, MCP server): Campaigns and follow-ups, MCP built in. Site: https://mailshake.com  Docs: https://api-docs.mailshake.com/
20. **Instantly** (API, MCP server): Sending at volume. Site: https://instantly.ai  Docs: https://developer.instantly.ai/mcp
21. **lemlist** (API, MCP server, Skill): Multichannel, ships a skill file. Site: https://www.lemlist.com  Docs: https://developer.lemlist.com/mcp/setup
22. **Smartlead** (API): Lots of inboxes, one API. Site: https://www.smartlead.ai  Docs: https://api.smartlead.ai/api-reference/campaigns/get-all

### Replies, CRM & glue

23. **Nylas** (API, MCP server): Read and reply across Gmail and Outlook. Site: https://www.nylas.com  Docs: https://developer.nylas.com/docs/dev-guide/mcp/
24. **HubSpot** (API, MCP server): CRM with an official MCP. Site: https://www.hubspot.com  Docs: https://developers.hubspot.com/ai-tools/mcp
25. **Attio** (API, MCP server): CRM with an MCP. Site: https://attio.com  Docs: https://docs.attio.com/mcp/overview
26. **Zapier MCP** (MCP server): Hooks your agent into thousands of apps. Site: https://zapier.com/mcp  Docs: https://zapier.com/mcp
27. **n8n** (API, MCP server): Build your own flows, MCP ready. Site: https://n8n.io  Docs: https://docs.n8n.io/

### Free agent skills

28. **Cold email rules skill** (Skill): Short emails, one proof, one ask. Site: https://sujanpatel.com/ai-resources/sujans-cold-email/  Docs: https://sujanpatel.com/ai-resources/sujans-cold-email/
29. **Hooks for X** (Skill): 14 hook patterns from 2,583 X posts. Site: https://sujanpatel.com/ai-resources/x-hooks/  Docs: https://sujanpatel.com/ai-resources/x-hooks/
30. **marketingskills** (Skill): Marketing skills, incl. cold email. Site: https://github.com/coreyhaines31/marketingskills  Docs: https://github.com/coreyhaines31/marketingskills

## Rules

- Human approves every send.
- Check the docs for current pricing, limits and sending rules before you start.
- Warm up new inboxes and keep volume low at first.

---

From Sujan Patel's free AI skills library, updated when our agents hit new mistakes: https://sujanpatel.com/ai-resources/cold-email-agent-tools/

Brought to you by Mailshake (https://mailshake.com)
