---
status: installed
created: 2026-06-22
type: config
service: feishu-mcp
---

# Feishu MCP Server 安装记录

## 已安装

- **包**: `feishu-docx-mcp@0.2.2`（基于飞书开放平台 API）
- **配置文件**: `/.mcp.json`
- **凭证来源**: n8n 飞书发票机器人（`cli_aaadc4cb0b7adbfd`）

## 用途

让 Claude 直接读取飞书文档和 Wiki 链接内容。

## ⚠️ 待办

飞书 App 权限尚未完全配置。需在飞书开放平台补充：
1. `docx:document:read` — 读取文档内容
2. `wiki:wiki:read` — 读取知识库文档

完成后回到这里继续验证即可。
