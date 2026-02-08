# Getting Started

## Prerequisites

| Requirement | Minimum Version |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | Latest recommended |
| Node.js | 18+ |
| Swift | 6+ |

## Installation

### Option A: npm (easiest)

```bash
# Run directly without installing
npx mcp-baepsae@latest

# Or install globally
npm install -g mcp-baepsae
```

> On macOS, the Swift native binary is built automatically during install. If Swift is not available, the server still works with simctl-based features.

### Option B: Build from source

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Permissions

**Accessibility permission is required** for UI automation features (`describe_ui`, `tap` by ID).

1. Open **System Settings** > **Privacy & Security** > **Accessibility**
2. Enable your terminal (Terminal, iTerm2, VSCode) or command runner (`node`, `openclaw`)
3. If the app is missing, click `+` and add it manually

## Quick Start

After installation, register with your MCP client:

```bash
# Register for all supported clients at once
bash scripts/install.sh --tool all
```

See [[MCP Client Setup]] for detailed per-client instructions.

## Build Commands

```bash
npm run build       # Build TypeScript + Swift native binary
npm test            # Contract/integration tests
npm run test:real   # Real simulator smoke test (requires booted simulator)
npm run verify      # Run test + test:real
```
