# TradingView-Claude-Integration


# Connect Claude to TradingView Desktop

Everything you need to get AI-controlled charts working on your Mac. One-time setup, then two commands to launch every day.

## What You Need

- **TradingView Desktop** installed with an active subscription
- **macOS** — this guide is Mac-specific
- **Terminal** — press Cmd + Space, type "Terminal", hit Enter

## Setup Steps

### 1. Install Homebrew

Homebrew is a package manager for Mac. Already have it? Check with `brew --version` and skip to Step 2.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then update it:

```bash
brew update
```

**Permissions error?** If you see "/opt/homebrew is not writable", run:
```bash
sudo chown -R $(whoami) /opt/homebrew
```

### 2. Install Node.js

The MCP server needs Node.js 18 or newer.

```bash
brew install node
```

Verify:

```bash
node -v
```

**Expected:** v22.x.x or similar — anything 18+ works.

### 3. Install Claude Code

Claude Code is Anthropic's terminal AI agent. It connects to the TradingView MCP server.

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

**Note:** You need a paid Anthropic account (Pro or Max) to use Claude Code. You'll sign in the first time you run `claude`.

### 4. Clone the MCP Repo

Download the server code and install dependencies.

```bash
cd ~
git clone https://github.com/tradesdontlie/tradingview-mcp.git
cd tradingview-mcp
npm install
```

**Important:** `cd ~` puts you in your home folder. The repo lands at `/Users/YOURNAME/tradingview-mcp`. Don't clone it inside another copy of itself.

### 5. Register the MCP Server

Tell Claude Code where to find the TradingView server. One-time command — saved permanently.

```bash
claude mcp add tradingview node ~/tradingview-mcp/src/server.js
```

**Done.** You never need to run this again unless you move the folder.

### 6. Launch TradingView in Debug Mode

Close TradingView fully, then relaunch with the debug port.

```bash
~/tradingview-mcp/scripts/launch_tv_debug_mac.sh
```

**Script not working?** Launch manually instead:
```bash
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222
```

Confirm the debug port is open in a new terminal tab:

```bash
curl -s http://localhost:9222/json/version
```

**Expected:** A JSON block mentioning "TradingView" and "Chrome". That means it's ready.

### 7. Start Claude Code & Verify

Launch Claude Code:

```bash
claude
```

**Optional — autonomous mode:** You can add `--dangerously-skip-permissions` to auto-approve all tool calls without being prompted each time. This lets Claude work fully autonomously. However, I'd only recommend this on a dedicated second computer — not on your main machine with crypto wallets, browser extensions, or sensitive accounts logged in.

```bash
claude --dangerously-skip-permissions
```

Once loaded, type:

```
Use tv_health_check to verify TradingView is connected
```

**You should see** your symbol, timeframe, chart type, and "CDP connection: Active". That means everything works.

## Daily Launch

Setup is done. Every day after this, it's just:

1. Launch TradingView in debug mode:

```bash
~/tradingview-mcp/scripts/launch_tv_debug_mac.sh
```

2. Wait for your chart to load

3. Start Claude Code:

```bash
claude
```

Or with autonomous mode on a dedicated machine:

```bash
claude --dangerously-skip-permissions
```

4. Talk to Claude — it connects to your chart automatically

## What You Can Do

- **Read Your Chart** — "What's on my chart right now?"
- **Navigate** — "Switch to AAPL on the daily"
- **Pine Script Dev** — "Write an RSI divergence indicator and compile it"
- **Multi-Chart Layouts** — "Set up a 2x2 grid with NQ, ES, YM, and GC"
- **Draw on Charts** — "Draw a horizontal line at 24500"
- **Manage Alerts** — "Set a price alert at 100,000"
- **Strategy Testing** — "Test mean reversion on SOLUSDT"
- **Screenshots** — "Take a screenshot of my chart"

Just describe what you want in plain English. Claude picks the right tool automatically.

## Troubleshooting

### Connection refused

TradingView isn't running with the debug flag. Close it and relaunch:

```bash
~/tradingview-mcp/scripts/launch_tv_debug_mac.sh
```

Or manually:

```bash
/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222
```

### Node version too old

Check your version — needs to be 18+:

```bash
node -v
```

If it's below 18, update:

```bash
brew install node
```

### MCP server not showing in Claude Code

Re-register the server and restart Claude Code:

```bash
claude mcp add tradingview node ~/tradingview-mcp/src/server.js
```

### /opt/homebrew not writable

Fix permissions (enter your Mac password when prompted):

```bash
sudo chown -R $(whoami) /opt/homebrew
```

### Broke after TradingView update

The MCP uses undocumented APIs. Pin your TradingView Desktop version to stay stable.

### Nested tradingview-mcp/tradingview-mcp folder

Delete the inner copy:

```bash
rm -rf ~/tradingview-mcp/tradingview-mcp
```

## Credits & Resources

**Guide Author:** [@SebMontgomery on X](https://x.com/SebMontgomery)  
*Friday 3rd April 2026*

**GitHub Repository:** [github.com/tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp)

**Original Post:** [@Tradesdontlie on X](https://x.com/Tradesdontlie/status/2039080409581891890)


## YouTube Video Source

[TradingView Claude Integration Demo](https://youtu.be/4z1I0u1UnXQ?si=Cljmi58ZCvYf7fdJ)

Not affiliated with TradingView Inc. · Requires a valid TradingView subscription · Not financial advice
