# 贡献指南

感谢您为 mcp-baepsae 做出贡献！🐦

## 开发环境搭建

```bash
git clone https://github.com/oozoofrog/mcp-baepsae.git
cd mcp-baepsae
npm install
npm run build
```

## 构建

```bash
npm run build          # TypeScript + Swift 完整构建
npm run build:ts       # 仅 TypeScript
npm run build:native   # 仅 Swift 原生
npm run dev            # TypeScript watch 模式
```

## 测试

```bash
npm test               # 契约测试
npm run test:real      # 真实模拟器测试（需要启动模拟器）
npm run verify         # 完整测试套件
```

## 添加新工具

1. **TypeScript 服务器** (`src/index.ts`)：`zod` Schema 定义 → MCP 工具注册 → 原生调用
2. **Swift 原生** (`native/Sources/main.swift`)：实现子命令
3. **添加测试**：契约 + 真实测试
4. **更新文档**：README + Wiki

## Pull Request

1. Fork 并创建 feature 分支
2. 通过 `npm run verify` 确认所有测试通过
3. 在 PR 描述中说明变更内容和测试结果

## 许可证

MIT License
