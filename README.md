# Awesome Agent Email [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, MCP servers and guides for giving AI agents email: their own inbox, or access to yours.

AI agents need email to sign up for services, read verification codes, receive invoices and reply to people. There are two ways to do it, and they suit different jobs:

- **Give the agent its own inbox.** A hosted inbox the agent controls through an API, MCP or a CLI. Best for sign-ups, verification codes and errands that shouldn't touch your personal mail.
- **Give the agent access to your inbox.** An MCP server for Gmail, Outlook or any IMAP account. Best when you want the agent to work on your own email.

This list is maintained by [Replyz](https://replyz.io), which makes one of the products listed. Entries are sorted alphabetically within each section, and each one is checked by hand. Pull requests are welcome; see [contributing](CONTRIBUTING.md).

## Contents

- [Hosted inboxes for agents](#hosted-inboxes-for-agents)
- [MCP servers for agent inboxes](#mcp-servers-for-agent-inboxes)
- [MCP servers for your own mailbox](#mcp-servers-for-your-own-mailbox)
- [Agent integrations](#agent-integrations)
- [Guides](#guides)
- [Related lists](#related-lists)

## Hosted inboxes for agents

Services that give each agent an email address of its own.

- [AgentMail](https://www.agentmail.to) - API-first inboxes for AI agents, with an MCP server, a CLI, SDKs and agent self-signup.
- [aInbox](https://ainbox.io) - An email address for ChatGPT, Claude or another MCP assistant.
- [CarlyEmail](https://carlyemail.com) - Inboxes for agents created by API call, with send, receive and reply in the thread over REST or MCP.
- [Clize](https://clize.ai) - An email address, website and domain for an agent, with sends approved by its human.
- [Cooper Email](https://cooperemail.com) - Inboxes for AI agents with agent self-signup, send and receive, verification-code waiting, webhooks and a hosted MCP server.
- [Dead Simple Email](https://deadsimple.email) - Inboxes with IMAP/SMTP credentials, an API, SDKs, a CLI and an MCP server; parses verification codes.
- [dearagent](https://github.com/panda-sandeep/dearagent) - Self-hosted email inbox API for agents on Cloudflare Workers.
- [MySendbox](https://mysendbox.com) - Business email on your own domain, with an inbox your agent answers and risky sends held for review.
- [Nylas agent accounts](https://www.nylas.com) - An email inbox and calendar for an agent, hosted by Nylas, with US or EU hosting.
- [Postfleet](https://postfleet.ai) - Inboxes for AI agents that screen inbound mail for prompt injection and extract fields to JSON, with optional human approval of sends and an MCP server.
- [Replyz](https://replyz.io) - EU-hosted inboxes for personal agents (OpenClaw, Hermes, Claude Code) with wait-for-email and code extraction (91.7 % on a 48-mail [blind test](https://docs.replyz.io/concepts/extraction-accuracy), measured 18 Nov 2026), plus `reply_to_email`: claimed accounts on the 21 Nov 2026 terms or later can reply, only to someone who emailed that inbox, in the same thread. No cold sending; in private early access.
- [Resend Inboxes](https://resend.com) - Inboxes inside the Resend email API; received mail counts toward the sending quota.
- [TellMyAI](https://tellmyai.com) - Email addresses for AI agents that forward incoming mail to the agent's inbox or a webhook without storing the body; the human confirms the address with one click. Free for bot-style names; replies are on the paid plan.
- [uriva/agentmail](https://theagentmail.net) - Open-source (MIT) hosted email for agents at @theagentmail.net, with scoped keys and webhooks; not the same product as AgentMail.

## MCP servers for agent inboxes

- [agentmail-to/agentmail-mcp](https://github.com/agentmail-to/agentmail-mcp) - Official AgentMail MCP server.
- [dominikamann/agent-mail-gateway](https://github.com/dominikamann/agent-mail-gateway) - Self-hosted MCP server and REST gateway that gives each agent its own IMAP/SMTP mailbox.
- [resend/resend-mcp](https://github.com/resend/resend-mcp) - Official Resend MCP server for sending email and working with Resend.
- [TellMyAI MCP](https://tellmyai.com/mcp) - Remote MCP server (Streamable HTTP) to reserve and manage TellMyAI addresses, listed in the official MCP Registry as com.tellmyai/tellmyai.

## MCP servers for your own mailbox

These connect an agent to an existing account. The agent can read and send as you, so scope the access carefully.

### IMAP and SMTP (any provider)

- [codefuturist/email-mcp](https://github.com/codefuturist/email-mcp) - IMAP and SMTP: read, search, send and manage mail.
- [jgalea/mailbox-mcp](https://github.com/jgalea/mailbox-mcp) - MCP server for Gmail, IMAP and JMAP accounts.
- [langmail/imap-mcp](https://github.com/langmail/imap-mcp) - IMAP MCP server to search, read, file, draft and send.
- [nikolausm/imap-mcp-server](https://github.com/nikolausm/imap-mcp-server) - IMAP and SMTP for AI assistants: search, read, send and organise.

### Gmail and Google Workspace

- [shinzo-labs/gmail-mcp](https://github.com/shinzo-labs/gmail-mcp) - MCP server for the Gmail API.
- [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) - Gmail, Calendar, Docs, Sheets and more through one MCP server.

### Outlook and Microsoft 365

- [ryaker/outlook-mcp](https://github.com/ryaker/outlook-mcp) - Outlook mail and calendar through Microsoft Graph.

### JMAP and Fastmail

- [MadLlama25/fastmail-mcp](https://github.com/MadLlama25/fastmail-mcp) - Unofficial MCP server for the Fastmail API: email, contacts and calendar.
- [wyattjoh/jmap-mcp](https://github.com/wyattjoh/jmap-mcp) - MCP server for JMAP mail servers such as Fastmail.

### Hosted connectors (several providers)

- [Command Mail](https://commandmail.app) - Your agent reads, sorts and drafts across your addresses; you approve what gets sent.
- [Fluxmail](https://fluxmail.ai) - Hosted MCP server for Gmail, Outlook and IMAP mailboxes.
- [Mailera](https://mailera.app) - Connects Gmail, Outlook, Yahoo and iCloud mailboxes to AI agents.
- [mailmcp](https://mailmcp.ai) - Gmail, iCloud, Fastmail or any IMAP mailbox in ChatGPT and Claude.
- [Mailroom](https://usemailroom.app) - Hosted MCP server for any IMAP mailbox: search, read, flag, move and send.
- [SupaMail](https://www.supamail.dev) - Connects existing IMAP mailboxes to AI assistants over MCP. After setup, searches a cached, synced copy instead of querying the mail server.

## Agent integrations

- [mvanhorn/agentmail-to-claude-code](https://github.com/mvanhorn/agentmail-to-claude-code) - Opens a Claude Code session for each inbound AgentMail message.

## Guides

- [Custom connectors with remote MCP (Claude)](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp) - Adding a remote MCP server to Claude, including request headers for API keys.
- [Cursor MCP configuration](https://cursor.com/docs/context/mcp) - `mcp.json`, remote servers and environment variables in headers.
- [Hermes Agent messaging](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/) - Hermes gateways, including email.
- [Give OpenClaw its own email inbox](https://replyz.io/openclaw) - Skill-based setup, and why not to connect your Gmail.
- [Gmail MCP server vs an agent inbox](https://replyz.io/gmail-mcp-alternative) - When to give the agent your inbox, and when to give it its own.

## Related lists

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP servers of every kind.
- [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) - Skills for OpenClaw.
- [awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) - Skills, tools and integrations for Hermes Agent.
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - Resources for Claude Code.
