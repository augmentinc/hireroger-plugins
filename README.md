# Hire Roger plugins

This repository holds Hire Roger's plugin for Claude, Find Leads & Write Cold Emails by Hire Roger, which finds the
people who would buy from you, writes your cold emails and LinkedIn messages and answers the replies. The plugin lives
in [plugins/hire-roger](plugins/hire-roger), and its [README](plugins/hire-roger/README.md) says what it does, what works
without an account and what data goes where.

In Claude Code you install it by adding this repository as a marketplace:

```
/plugin marketplace add augmentinc/hireroger-plugins
/plugin install hire-roger@hireroger
```

The root of the repository also carries the files that other apps read, which all point to the same server,
https://mcp.hireroger.com/mcp/directory: `plugin.json` and `mcp.json` in the open Agent Plugins layout that ChatGPT,
Codex and Cursor load, with the skills read from `plugins/hire-roger/skills/`, and `server.json` for the MCP registry.
The setup guide for every app, API keys included, is at https://www.hireroger.com/docs/mcp.

Write to support@hireroger.com with any question about the plugin or about the data Roger holds.
