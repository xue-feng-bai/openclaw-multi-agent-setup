# OpenClaw 多 Agent 配置指南 Skill

交互式 OpenClaw 多 Agent 机器人配置完整指南。从零开始，一步步教你配置 5 个 AI Agent 团队（大白-主管、小智-生活助理、Kai-工作助理、Ava-自媒体助理、噜噜-电子宠物）。

## 特性

- ✅ 完整的飞书应用配置指南
- ✅ 两种配置方式（agents.list 推荐 + bindings 传统）
- ✅ 官方插件功能覆盖（流式输出、独立上下文、群组回复）
- ✅ 61 个官方权限列表
- ✅ 14 个常见问题排查
- ✅ 官方诊断工具使用指南
- ✅ 向后兼容，不影响现有用户

## 文件说明

- `openclaw-multi-agent-setup-SKILL.md` - 主配置指南（5169 行，8 大章节）

## 快速开始

将 skill 文件复制到你的 Claude Code 技能目录：

```bash
cp openclaw-multi-agent-setup-SKILL.md ~/.claude/skills/
```

然后在 Claude Code 中使用：

```
请使用 openclaw-multi-agent-setup skill 帮我配置多 Agent 系统
```

## 目录

1. [准备工作](#1-准备工作)
2. [飞书应用配置](#2-飞书应用配置)
3. [OpenClaw 核心配置](#3-openclaw-核心配置)
4. [创建 Agent 团队](#4-创建-agent-团队)
5. [配置协作通信](#5-配置协作通信)
6. [启动与验证](#6-启动与验证)
7. [常见问题排查](#7-常见问题排查)
8. [维护与优化](#8-维护与优化)

## 主要内容

### 飞书应用配置
- 创建 5 个飞书应用
- 配置 61 个官方权限（消息、联系人、日历、文档、表格等）
- 配置事件订阅（长连接模式）

### OpenClaw 核心配置
- 安装和配置 OpenClaw
- agents.list 配置（推荐）
- bindings 路由配置（传统方式）
- 流式输出和独立上下文
- 三种群回复模式

### Agent 协作
- agentToAgent 通信配置
- AGENTS.md 角色定义
- 会话隔离（session.dmScope）

### 问题排查
14 个常见问题及解决方案：
- Unknown channel ID 错误
- Agent 调用工具后停止响应
- 502 错误 - 飞书事件订阅问题
- 流式输出不工作
- 群聊中机器人不回复
- 等等...

### 维护与优化
- 日常监控脚本
- 自动化维护
- 性能优化
- 配置迁移指南
- 故障恢复
- 官方诊断工具使用

## 基于真实实战经验

本指南基于真实部署经验总结，包含：
- ✅ 所有踩坑和解决方案
- ✅ 完整的配置示例
- ✅ 实用的脚本工具
- ✅ 最佳实践建议

## 技术栈

- **OpenClaw** - AI Agent 框架
- **飞书开放平台** - 多机器人配置
- **GLM-4.7** - 推荐使用的模型
- **Shell Scripts** - 自动化脚本

## 参考资源

- [OpenClaw 官方文档](https://github.com/junge-ai/openclaw)
- [飞书开放平台](https://open.feishu.cn/)
- [飞书官方插件文档](https://www.feishu.cn/content/article/7613711414611463386)

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！
