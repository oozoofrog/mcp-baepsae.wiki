# 入门指南

## 前置要求

| 要求 | 最低版本 |
|---|---|
| macOS | 14+ |
| Xcode + iOS Simulator | 建议使用最新版 |
| Node.js | 18+ |
| Swift | 6+ |

## 安装

### 选项A：npm（最简单）

```bash
# 直接运行无需安装
npx mcp-baepsae@latest

# 或全局安装
npm install -g mcp-baepsae
```

> 在macOS上，Swift原生二进制文件会在安装期间自动构建。如果Swift不可用，服务器仍可通过基于simctl的功能正常工作。

### 选项B：从源代码构建

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## 权限

**需要辅助功能权限**才能使用UI自动化功能（`describe_ui`、通过ID进行`tap`等）。

1. 打开**系统设置** > **隐私与安全性** > **辅助功能**
2. 启用您的终端（Terminal、iTerm2、VSCode）或命令运行器（`node`、`openclaw`）
3. 如果应用未列出，点击`+`手动添加

## 快速开始

安装后，在MCP客户端中注册：

```bash
# 一次性注册到所有支持的客户端
bash scripts/install.sh --tool all
```

有关每个客户端的详细说明，请参阅[[zh-MCP-Client-Setup]]。

## 构建命令

```bash
npm run build       # 构建TypeScript + Swift原生二进制文件
npm test            # 合约/集成测试
npm run test:real   # 真实模拟器冒烟测试（需要已启动的模拟器）
npm run verify      # 运行test + test:real
```
