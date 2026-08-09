# TradingView MCP Server — Setup Notes

Reference notes for wiring [tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)
into a local Claude Code install. This is documentation only — the server itself
lives in its own repository and must be installed on your own machine, since it
bridges to a locally running TradingView Desktop app over the Chrome DevTools
Protocol (CDP). None of this runs against `first-pr-demo` itself.

## What it is

An MCP bridge that gives Claude read/write access to a TradingView Desktop
chart running on your machine: Pine Script editing, chart navigation, drawing,
alerts, replay, and screenshots. It talks to TradingView over CDP on
`localhost:9222` — nothing leaves your machine unless you choose to pipe
output somewhere yourself.

## 1. Clone and install

```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git
cd tradingview-mcp
npm install
```

No install-time scripts run beyond normal `npm install` — worth a quick look
at `package.json` yourself before trusting any third-party MCP server.

## 2. Add it to your MCP config

Edit your **local** `~/.claude/.mcp.json` and merge in the `tradingview`
entry — don't overwrite any servers you already have configured:

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "node",
      "args": ["/absolute/path/to/tradingview-mcp/src/server.js"]
    }
  }
}
```

## 3. Launch TradingView with the debug port open

TradingView Desktop must be running with CDP enabled, bound to `localhost`
only (per the project's own `SECURITY.md` — never expose port 9222 to your
network or the internet):

- **Linux**: `./scripts/launch_tv_debug_linux.sh` (auto-detects the install path)
- **Mac**: `/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222`
- **Windows**: `scripts/launch_tv_debug.bat` (resolves the MSIX/Store install path)
- Or, once the MCP server is connected, ask Claude to run the `tv_launch` tool —
  it auto-detects TradingView across all three platforms.

## 4. Verify the connection

Restart Claude Code so it picks up the new MCP server, then ask it to run
`tv_health_check`. It reports the CDP connection status and current chart
state.

## Notes from vetting this server

- No `preinstall`/`postinstall` scripts in `package.json`.
- `npm audit` currently reports 8 known issues in transitive dependencies
  (hono, brace-expansion, js-yaml, ip-address, body-parser, fast-uri) — mostly
  ReDoS/DoS-class, not RCE. Run `npm audit fix` in your local clone if you
  want them tightened before use.
- Scope is explicitly local-only per the project's `SECURITY.md`.
