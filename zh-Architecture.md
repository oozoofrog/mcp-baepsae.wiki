# 架构

## 概述

mcp-baepsae由两层组成：

```
┌─────────────────────────────────────────┐
│         MCP Client (Claude, Codex, ...) │
└──────────────────┬──────────────────────┘
                   │ stdio (JSON-RPC)
┌──────────────────▼──────────────────────┐
│         TypeScript MCP Server           │
│         (src/index.ts)                  │
│  - MCP协议处理                           │
│  - 工具定义和参数验证                     │
│  - 进程管理和超时                         │
└──────────────────┬──────────────────────┘
                   │ subprocess (spawn)
┌──────────────────▼──────────────────────┐
│         Swift Native Bridge             │
│         (native/Sources/main.swift)     │
│  - macOS Accessibility API              │
│  - iOS模拟器控制（simctl）                │
│  - UI元素遍历和操作                       │
└─────────────────────────────────────────┘
```

## 项目结构

```
mcp-baepsae/
├── src/
│   └── index.ts            # MCP服务器（TypeScript） — 约1100行
├── native/
│   ├── Package.swift       # Swift包定义
│   └── Sources/
│       └── main.swift      # 原生二进制文件 — 约1830行
├── scripts/
│   └── install.sh          # MCP客户端自动安装脚本
├── tests/
│   ├── mcp.contract.test.mjs  # 合约测试
│   └── mcp.real.test.mjs      # 真实模拟器测试
├── dist/                   # 构建的JS输出
├── server.json             # MCP服务器元数据
├── package.json
└── tsconfig.json
```

## 通信流程

1. **MCP客户端**通过stdio发送JSON-RPC消息
2. **TypeScript服务器**（`@modelcontextprotocol/sdk`）解析请求
3. 使用`zod`验证参数
4. 通过`spawn`执行**原生二进制文件**的子命令和参数
5. 解析结果并作为MCP响应返回

## 原生二进制子命令

| 子命令 | 功能 |
|---|---|
| `describe-ui` | 辅助功能树遍历 |
| `search-ui` | UI元素搜索 |
| `tap` | 基于坐标/ID的点击 |
| `type` | 文本输入 |
| `swipe` | 滑动手势 |
| `key` / `key-sequence` / `key-combo` | 键盘输入 |
| `screenshot` / `screenshot-app` | 屏幕捕获 |
| `record-video` / `stream-video` | 视频录制/流式传输 |
| ... | 其他UI自动化命令 |

## 技术栈

- **TypeScript** + `@modelcontextprotocol/sdk` — MCP协议实现
- **zod** — 运行时模式验证
- **Swift 6** — macOS Accessibility API原生桥接
- **Node.js 18+** — 服务器运行时
