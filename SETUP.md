# Connecting the Robinhood trading agent

This repo registers `robinhood-trading` as a project-scoped MCP server
(see `.mcp.json`), pointing at `https://agent.robinhood.com/mcp/trading`.
Adding that config is all a *remote* Claude Code session can do — actually
authorizing the connection has to happen locally, in your own browser,
logged in as you. It cannot be completed from a sandboxed/cloud session,
since those environments block outbound access to this host by policy.

## Steps (run locally)

1. Make sure you have a Robinhood account with the agentic trading
   feature enabled. Check Robinhood's own documentation/app for how to
   enroll if you haven't already — that enrollment step is outside
   Claude Code entirely.
2. Clone this repo and check out this branch:
   ```
   git clone <this repo>
   cd robinhood
   git checkout claude/robinhood-trading-mcp-cqxl9o
   ```
3. Start Claude Code in the repo root:
   ```
   claude
   ```
   Claude Code will pick up `.mcp.json` automatically.
4. Run `/mcp` inside the session to see the status of the
   `robinhood-trading` server. If it requires authentication, `/mcp` will
   walk you through it — typically an OAuth flow that opens your browser,
   has you log into Robinhood, and asks you to approve the specific
   scopes the agent is requesting (e.g. viewing positions, placing
   orders). Read those scopes carefully before approving.
5. Once connected, `/mcp` should show `robinhood-trading` as authenticated.
   Trading tools exposed by the server will then be available in that
   local session.

## Before you approve

This grants an AI agent the ability to act on a real brokerage account.
Treat the OAuth approval like handing over a financial credential:

- Confirm the domain in the browser is actually `agent.robinhood.com` /
  `robinhood.com` before entering credentials.
- Check exactly which scopes/permissions are being requested (read-only
  vs. order placement, position limits, etc.) if the consent screen shows
  them.
- Revoke access from your Robinhood account settings if you ever want to
  cut off the connection.
