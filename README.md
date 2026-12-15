# Roger for AI agents

Roger runs outbound sales. Connect it to find and enrich leads, build and launch outbound campaigns, and triage and answer replies, all from your agent.

This repository is Roger's Claude plugin: it connects Claude to Roger's hosted MCP server and adds operating skills
that show the agent how to run Roger's workflows well. You need a Roger account on an active plan.
Setup guide for every app: https://www.hireroger.com/docs/mcp

## Connect

- **Claude Code:** add this repository as a marketplace, then install the plugin:
  `/plugin marketplace add augmentinc/hireroger-plugins` then `/plugin install hire-roger@hireroger`.
- **claude.ai, Claude Desktop, ChatGPT, Cursor, Codex and other MCP apps:** add the server URL
  `https://mcp.hireroger.com/mcp` (Streamable HTTP), sign in to Roger and choose what the app may do: Read, or Review first (the
  default: every change waits for you in Roger). Apps that identify themselves with a client metadata document (Claude
  Code and ChatGPT do) also offer Act under Advanced: everyday changes (contacts, drafts, settings) apply directly.
- **Headless agents:** create an API key on Roger's APIs page, turn on its agent access under Settings, AI apps (and
  choose its access level there), and send it as `Authorization: Bearer rgr_live_…`.

The package has both Claude's plugin layout (`.claude-plugin/`) and the open Agent Plugins layout (root `plugin.json`
and `mcp.json`) that ChatGPT, Codex and Cursor load; listings there come through each platform's plugin directory.

The plugin connects to `https://mcp.hireroger.com/mcp/directory`, which leaves out AI image and video generation.
`https://mcp.hireroger.com/mcp` has every tool your access level allows.

## What the agent can do

Find and enrich leads, manage contacts, build and launch outbound email and LinkedIn campaigns, approve sequences, read
and answer replies, and read performance. Rarer actions come in tool packs, switched on per connection in Roger under Settings, AI apps.

Every change returns a receipt and is listed in Roger under Settings, AI apps, Activity, where you can also disconnect
an app at any time. Sending to real people, spending credits and deleting always wait for a person in Roger.

## Data and privacy

Roger acts only inside the organization you sign in to and only with the access level you grant. Tool results come
from your own Roger account. See https://www.hireroger.com/privacy and https://www.hireroger.com/terms.

## Data sources, removal and opt-outs

**Where the data comes from.** Roger finds business contacts with Exa (search over public web pages and professional
profiles) and, for campaigns built on a company's LinkedIn followers, Followerli. Work emails are found with Wiza and
AnyMailFinder and checked with MillionVerifier. Customers also add their own contacts.

**Removal.** To be removed, email support@hireroger.com. We add you to one do-not-contact list shared across every Roger
account: Roger's search and enrich tools leave you out for every customer, and every campaign email Roger sends (first
emails and follow-ups), from any account, is checked against the list before it goes out.

**Opt-outs.** Campaign emails carry a one-click unsubscribe (List-Unsubscribe). When someone unsubscribes, or replies by
email or on LinkedIn asking to stop, Roger stops every message to them from that customer and adds them to that
customer's do-not-contact list, which later campaigns skip.

**Legal basis.** We hold business contact details under legitimate interests, for relevant business-to-business
outreach to people in their professional role.

## Support

support@hireroger.com
