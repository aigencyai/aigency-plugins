# Aigency Shopper Intelligence

Official Aigency installation packages for Claude Code and Codex. Includes only the public MCP endpoint and guidance—no credentials, customer records, executable hooks or local server. Installing the plugin does not grant data access. Access requires an approved account, the existing portal login and explicit browser approval.

## Claude Code

In Claude Code, enter these commands one at a time:

```text
/plugin marketplace add aigencyai/aigency-mcp-plugin
/plugin install aigency-shopper-intelligence@aigency
```

Reload/restart if prompted. Open `/mcp`, select the plugin's `shopper-intelligence` server and choose **Authenticate**. The installed plugin's `/plugin` details may also offer sign-in. Approve in your browser and return to Claude Code. Keep the client open during approval. Do not paste callback URLs or credentials into chat.

## Codex

In your terminal (not an agent's background shell):

```sh
codex plugin marketplace add aigencyai/aigency-mcp-plugin
codex plugin add aigency-shopper-intelligence@aigency
```

For Codex CLI, run `codex mcp login shopper-intelligence` in your own terminal and complete browser approval. In desktop clients supporting repository marketplaces, restart if needed, open Plugins, select the Aigency source and install Aigency Shopper Intelligence, then use its Connect/Sign in action. Availability and labels vary by client version; this is a repository marketplace, not a listing in the curated public directory.

If your Codex version cannot connect bundled MCP servers through the plugin UI, use the documented native MCP fallback at https://aigency-portal-mcp.web.app/mcp/oauth-setup.md. Do not edit token files or attempt to pass an authorization code manually.

## Verify

Ask: **How often did the assistant resolve shoppers' questions?**

A successful real tool response includes the approved dataset release. Only aggregates are available; some breakdowns are withheld for privacy. Installing or signing in alone does not verify a successful query.

Manage/revoke access: https://aigency-portal-mcp.web.app/account/settings/mcp

This package preserves existing connections. Remove an old API-key connection only after the new one works and you choose to remove it.
