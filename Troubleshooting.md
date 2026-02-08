# Troubleshooting

## Common Issues

### `Invalid environment variable format` (Claude setup)

**Cause:** Incorrect environment variable format.

**Solution:**
```bash
# Use the latest install.sh
bash scripts/install.sh --tool claude-code

# Or specify the correct format manually
claude mcp add --env="BAEPSAE_NATIVE_PATH=/path/to/binary" baepsae -- node /path/to/dist/index.js
```

### `Missing native binary` error

**Cause:** The Swift native binary has not been built.

**Solution:**
```bash
npm run build
# Verify
ls native/.build/release/baepsae-native
```

### OpenCode doesn't show `baepsae`

**Solution:**
```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
# Check the config file
cat ~/.config/opencode/opencode.json
```

### Copilot not auto-registered

**Cause:** Copilot MCP operates in interactive/session-based mode.

**Solution:**
```bash
bash scripts/install.sh --tool copilot --interactive
```

### Real smoke test is skipped

**Cause:** No booted iOS simulator is available.

**Solution:**
```bash
# Boot a simulator first, then run tests
xcrun simctl boot "iPhone 16"
npm run test:real
```

### Accessibility permission errors

When UI automation tools like `describe_ui` or `tap` don't work:

1. Open **System Settings** > **Privacy & Security** > **Accessibility**
2. Enable your terminal app (Terminal, iTerm2, VSCode, etc.)
3. If the app isn't listed, click `+` to add it manually
4. Restart the terminal after adding

### Timeout errors

The default timeout is 30 seconds. `describe_ui` can be slow on complex apps.

**Tips:**
- Use filter/pagination options with `describe_ui`
- Use subtree mode to query specific areas only

## Environment Diagnostics

```bash
# Check dependencies and environment status
bash scripts/install.sh --tool all --doctor
```

## Reporting Issues

If your problem is not resolved, please report it on [GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues).

Include the following information:
- macOS version
- Node.js version (`node --version`)
- Swift version (`swift --version`)
- Full error message
- MCP client being used
