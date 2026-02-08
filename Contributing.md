# Contributing

Thank you for contributing to mcp-baepsae! 🐦

## Development Setup

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## Project Structure

- `src/index.ts` — TypeScript MCP server (tool definitions, parameter validation, process management)
- `native/Sources/main.swift` — Swift native binary (Accessibility API, simctl)
- `scripts/install.sh` — MCP client installation script
- `tests/` — Contract and integration tests

## Development Workflow

### Build

```bash
npm run build          # Full build (TypeScript + Swift)
npm run build:ts       # TypeScript only
npm run build:native   # Swift native only
npm run dev            # TypeScript watch mode
```

### Test

```bash
npm test               # Contract tests
npm run test:real      # Real simulator tests (requires booted sim)
npm run verify         # Full test suite
```

### Adding a New Tool

1. **TypeScript server** (`src/index.ts`):
   - Define parameters with a `zod` schema
   - Register the MCP tool
   - Add native binary subcommand invocation logic

2. **Swift native** (`native/Sources/main.swift`):
   - Implement the new subcommand
   - Integrate with Accessibility API or simctl

3. **Add tests**:
   - Contract test in `tests/mcp.contract.test.mjs`
   - Real test in `tests/mcp.real.test.mjs`

4. **Update documentation**:
   - `README.md` / `README-KR.md`
   - Wiki Tool Reference

## Code Style

- TypeScript: Follow the project `tsconfig.json` settings
- Swift: Use Swift 6 concurrency model
- Parameter validation must use `zod`

## Pull Requests

1. Fork and create a feature branch
2. Ensure all tests pass with `npm run verify`
3. Include a description of changes and test results in your PR

## License

MIT License — contributions are subject to the same license.
