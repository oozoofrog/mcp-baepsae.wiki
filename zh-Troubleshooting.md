# 故障排除

## 常见问题

### `Missing native binary` 错误

**原因：** Swift 原生二进制未构建

```bash
npm run build
ls native/.build/release/baepsae-native
```

### 辅助功能权限错误

当 `describe_ui`、`tap` 等 UI 自动化工具不工作时：

1. **系统设置** > **隐私与安全** > **辅助功能**
2. 启用终端应用
3. 如不在列表中，点击 `+` 手动添加
4. 添加后重启终端

### 超时错误

默认超时为 30 秒。在 `describe_ui` 中使用过滤/分页选项或子树模式。

### OpenCode 中不显示 `baepsae`

```bash
bash scripts/install.sh --tool opencode --skip-install --skip-build
cat ~/.config/opencode/opencode.json
```

### 冒烟测试被跳过

**原因：** 没有已启动的 iOS 模拟器

```bash
xcrun simctl boot "iPhone 16"
npm run test:real
```

## 环境诊断

```bash
bash scripts/install.sh --tool all --doctor
```

## 报告问题

请在 [GitHub Issues](https://github.com/oozoofrog/mcp-baepsae/issues) 上报告。

需包含：macOS 版本、Node.js 版本、Swift 版本、完整错误信息、使用的 MCP 客户端
