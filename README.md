# 🤖 OpenClaw 多 Agent 配置指南 Skill

> 交互式 OpenClaw 多 Agent 机器人配置完整指南 - 从零到生产级部署

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-blue)](https://claude.com/claude-code)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-AI%20Agent-green)](https://github.com/junge-ai/openclaw)

---

## 📖 项目简介

这是一个专为 **Claude Code** 用户设计的 OpenClaw 多 Agent 系统配置指南。通过交互式、流程化的方式，教你从零开始配置一个完整的 5 人 AI Agent 团队，并将其集成到飞书平台。

### 🎯 为什么选择这个指南？

- **✨ 完全零基础友好**：无需任何 AI 或编程经验，手把手教学
- **🔧 生产级质量**：基于真实生产环境部署经验，包含所有踩坑记录
- **📚 官方最佳实践**：整合 OpenClaw 和飞书官方文档，遵循推荐配置
- **🛠️ 实战脚本工具**：提供现成的健康检查、自动备份、诊断脚本
- **🐛 问题全覆盖**：14 个常见问题排查，解决 90% 的部署问题
- **🔄 持续更新**：跟随官方版本更新，补充最新功能特性

### 👥 你将配置的 5 个 AI Agent

| Agent | 角色 | 功能定位 |
|-------|------|----------|
| **大白** | AI 主管 | 团队协调、任务分配、质量把控 |
| **小智** | 生活助理 | 日程管理、生活建议、智能提醒 |
| **Kai** | 工作助理 | 代码开发、技术支持、文档编写 |
| **Ava** | 自媒体助理 | 内容创作、文案优化、社交媒体 |
| **噜噜** | 电子宠物 | 闲聊陪伴、情感交流、趣味互动 |

---

## ✨ 核心特性

### 🎨 完整的功能覆盖

- **✅ 飞书应用配置**
  - 5 个独立飞书应用创建指南
  - 61 个官方权限详解（消息、联系人、日历、文档、表格等）
  - 长连接事件订阅配置
  - 版本发布和权限申请最佳实践

- **✅ OpenClaw 核心配置**
  - 两种配置方式：`agents.list`（官方推荐）+ `bindings`（传统方式）
  - 会话隔离配置（`session.dmScope`）
  - 流式输出配置（实时显示回复）
  - 独立上下文会话（`threadSession`）
  - 三种群回复模式（@ 回复 / 全部回复 / 按群配置）

- **✅ Agent 团队构建**
  - 批量创建 Agent 工作区
  - 角色定义和个性化配置（BOOT.md、SOUL.md）
  - Agent 间通信配置（`agentToAgent` 工具）
  - 多模型支持（GLM-4.7、Kimi、Claude 等）

- **✅ 问题排查与维护**
  - 14 个常见问题及完整解决方案
  - 官方诊断工具使用指南（`/feishu doctor`）
  - 自动化监控脚本（健康检查、日志轮转、自动备份）
  - 配置迁移指南（从 bindings 迁移到 agents.list）

### 📊 内容规模

| 指标 | 数量 |
|------|------|
| 总行数 | **5,169** 行 |
| 章节数 | **8** 大章节 |
| 配置步骤 | **50+** 详细步骤 |
| 问题排查 | **14** 个常见问题 |
| 脚本工具 | **10+** 实用脚本 |
| 权限列表 | **61** 个官方权限 |

---

## 🚀 快速开始

### 前置要求

- **操作系统**：Ubuntu 20.04+ / macOS / 其他 Linux 发行版
- **Node.js**：>= 18.0.0
- **npm**：>= 9.0.0
- **飞书账号**：用于创建应用和测试
- **服务器权限**：root 或 sudo 权限
- **模型 API Key**：如智谱 AI、Kimi 等

### 安装步骤

#### 步骤 1：下载 Skill 文件

```bash
# 克隆本仓库
git clone https://github.com/xue-feng-bai/openclaw-multi-agent-setup.git
cd openclaw-multi-agent-setup

# 或直接下载单个文件
wget https://raw.githubusercontent.com/xue-feng-bai/openclaw-multi-agent-setup/main/openclaw-multi-agent-setup-SKILL.md
```

#### 步骤 2：复制到 Claude Code 技能目录

```bash
# 复制 skill 文件
cp openclaw-multi-agent-setup-SKILL.md ~/.claude/skills/

# 验证安装
ls -lh ~/.claude/skills/openclaw-multi-agent-setup-SKILL.md
```

#### 步骤 3：在 Claude Code 中使用

启动 Claude Code，在对话中说：

```
请使用 openclaw-multi-agent-setup skill 帮我配置多 Agent 系统
```

Claude Code 会自动加载该 skill 并引导你完成整个配置过程。

---

## 📚 详细目录

### 第 1 章：准备工作
- 环境检查清单（操作系统、Node.js、网络）
- 资源准备清单（飞书账号、API Key、服务器）
- 配置时间估算（30-60 分钟）
- 创建备份目录

### 第 2 章：飞书应用配置
- 飞书应用配置检查清单
- 创建 5 个飞书应用（图文教程）
- 配置 61 个官方权限（分类整理）
- 配置事件订阅（长连接模式）
- 验证应用配置
- 常见陷阱与注意事项

### 第 3 章：OpenClaw 核心配置
- OpenClaw 核心配置检查清单
- 安装 OpenClaw
- 配置 `openclaw.json`
  - agents.list 配置方式（推荐）
  - bindings 路由配置方式（传统）
  - 流式输出配置
  - 独立上下文会话
  - 三种群回复模式
- 验证配置语法
- 常见配置错误

### 第 4 章：创建 Agent 团队
- 创建 Agent 工作区检查清单
- 批量创建 Agent 工作区
  - 使用 agents.list 的创建流程（推荐）
  - 使用 openclaw agents add（传统方式）
- 配置 Agent 认证
- 定义 Agent 角色
  - 大白 - AI 主管（BOOT.md、SOUL.md）
  - 小智 - 生活助理
  - Kai - 工作助理
  - Ava - 自媒体助理
  - 噜噜 - 电子宠物
- 配置总结

### 第 5 章：配置协作通信
- 协作通信配置检查清单
- 理解 Agent 协作机制
  - agentToAgent 通信原理
  - 为什么需要 AGENTS.md
  - 会话隔离与 Agent 协作
- 验证协作配置
- 协作配置最佳实践

### 第 6 章：启动与验证
- 启动服务检查清单
- 启动 Gateway
- 启动所有 Agent
- 配对流程（关键步骤！）
- 功能验证
  - 私聊测试
  - 群聊测试
  - Agent 协作测试
- 完整验证清单

### 第 7 章：常见问题排查
- 问题诊断向导（快速定位问题）
- 问题 1：Unknown channel ID 错误 ⭐ 最常见
- 问题 2：Agent 调用工具后停止响应 ⭐ 最严重
- 问题 3：502 错误 - 飞书事件订阅问题
- 问题 4：Agent 间无法通信
- 问题 5：默认模型未设置
- 问题 6：认证配置缺失
- 问题 7：重复输出问题
- 问题 8：配置更改不生效
- 问题 9：配对未完成
- 问题 10：AGENTS.md 缺失
- 问题 11：agents.list 配置不生效
- 问题 12：会话混淆或上下文错误
- 问题 13：流式输出不工作
- 问题 14：群聊中机器人不回复
- 快速诊断脚本

### 第 8 章：维护与优化
- 日常监控（健康检查脚本）
- 自动化维护
  - 自动重启脚本
  - 配置备份脚本
  - 日志轮转配置
  - 设置定时任务
- 性能优化
  - 资源限制优化
  - 消息处理优化
  - 连接池优化
- 从 bindings 迁移到 agents.list
  - 何时需要迁移
  - 迁移前准备
  - 执行迁移
  - 验证迁移结果
  - 回滚方案
  - 迁移后优化
- 故障恢复
  - 配置回滚
  - 紧急修复脚本
  - 常见故障快速恢复
- 监控告警（可选）
  - 简单的邮件告警
  - Prometheus 监控（高级）
- **使用诊断命令**（新增）
  - 飞书内置诊断命令
  - 独立诊断工具
  - 诊断工具使用场景
  - 诊断工具对比
  - 诊断最佳实践
- 维护检查清单

---

## 💡 使用场景

### 适合人群

- **👨‍💻 开发者**：想快速搭建 AI 助手团队提高工作效率
- **🏢 团队管理者**：需要多个 AI Agent 协同处理不同业务
- **📱 创业者**：希望低成本构建智能客服或内容生产系统
- **🔬 技术爱好者**：想学习和实践 AI Agent 技术
- **🎓 学生/研究者**：需要实验多 Agent 协作场景

### 典型应用

1. **智能客服系统**
   - 大白：负责协调和质检
   - Kai：处理技术问题
   - Ava：处理内容创作需求
   - 小智：处理生活咨询

2. **内容生产流水线**
   - Ava：创作文案
   - Kai：技术实现
   - 大白：质量把控
   - 噜噜：提供灵感

3. **个人 AI 助理团队**
   - 小智：管理日程
   - Kai：协助工作
   - Ava：创作内容
   - 噜噜：日常陪伴

---

## 🛠️ 技术栈

| 组件 | 技术 | 说明 |
|------|------|------|
| **AI Agent 框架** | [OpenClaw](https://github.com/junge-ai/openclaw) | 开源 AI Agent 框架 |
| **即时通讯平台** | [飞书开放平台](https://open.feishu.cn/) | 多机器人配置 |
| **推荐模型** | GLM-4.7 | 智谱 AI 大模型 |
| **备选模型** | Kimi、Claude、GPT-4 | 支持多种大模型 |
| **自动化脚本** | Shell Scripts | Bash 脚本 |
| **配置管理** | JSON + YAML | 声明式配置 |

---

## 📖 配置示例

### agents.list 配置示例

```json
{
  "agents": {
    "list": [
      {
        "id": "dabai",
        "name": "大白",
        "default": true,
        "workspace": "~/.openclaw/agents/dabai",
        "model": {"primary": "zhipu/glm-4.7"}
      },
      {
        "id": "xiaozhi",
        "name": "小智",
        "workspace": "~/.openclaw/agents/xiaozhi",
        "model": {"primary": "zhipu/glm-4.7"}
      }
    ]
  },
  "session": {
    "dmScope": "per-account-channel-peer"
  },
  "channels": {
    "feishu": {
      "streaming": true,
      "threadSession": true,
      "requireMention": true,
      "accounts": {
        "dabai": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "大白",
          "groupPolicy": "open"
        }
      }
    }
  }
}
```

### 流式输出配置

```bash
# 启用流式输出
openclaw config set channels.feishu.streaming true

# 启用 Footer 显示
openclaw config set channels.feishu.footer.elapsed true
openclaw config set channels.feishu.footer.status true

# 禁用流式阻塞
openclaw config set channels.feishu.blockStreaming false
```

### 群组回复模式

```bash
# 模式 1：仅在 @ 时回复（推荐）
openclaw config set channels.feishu.requireMention true

# 模式 2：回复所有消息（需要权限）
openclaw config set channels.feishu.requireMention false

# 模式 3：按群组独立配置
openclaw config set channels.feishu.requireMention "open"
openclaw config set channels.feishu.groupConfig.oc_xxxxxxxxx.requireMention true
```

---

## 🔍 问题排查快速指南

### 常见问题速查表

| 问题 | 症状 | 快速解决 | 详细章节 |
|------|------|----------|----------|
| Unknown channel ID | Agent 无法启动 | 检查 channels.feishu.accounts 配置 | 7.2 |
| 工具调用停止 | Agent 无响应 | 切换到 GLM-4.7 模型 | 7.3 |
| 502 错误 | 飞书连接失败 | 检查事件订阅配置 | 7.4 |
| Agent 不通信 | agentToAgent 失败 | 检查 AGENTS.md 和工具配置 | 7.5 |
| 流式输出不工作 | 回复一次性显示 | 启用 streaming 配置 | 7.13 |
| 群聊不回复 | @ 机器人无响应 | 检查 requireMention 配置 | 7.14 |

### 使用诊断工具

```bash
# 在飞书中发送
/feishu start    # 快速检查
/feishu doctor   # 完整诊断

# 或使用命令行工具
npx @larksuite/openclaw-lark-tools doctor
npx @larksuite/openclaw-lark-tools doctor --fix  # 自动修复
```

---

## 📈 更新日志

### v1.1.0 (2026-03-15)

- ✨ 新增 61 个官方权限列表（从 15 个扩展）
- ✨ 新增流式输出配置指南
- ✨ 新增独立上下文会话（threadSession）
- ✨ 新增三种群组回复模式详解
- ✨ 新增问题 13：流式输出不工作
- ✨ 新增问题 14：群聊中机器人不回复
- ✨ 新增 8.8 节：使用诊断命令
- 📝 完善配置示例和验证脚本
- 🐛 修复文档中的格式问题

### v1.0.0 (2026-03-14)

- 🎉 初始版本发布
- ✅ 8 大章节完整配置指南
- ✅ 14 个常见问题排查
- ✅ 10+ 实用脚本工具
- ✅ 完整的配置示例

---

## 🤝 贡献指南

欢迎贡献代码、报告问题或提出改进建议！

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: 添加某个功能'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

### 报告问题

请在 [Issues](https://github.com/xue-feng-bai/openclaw-multi-agent-setup/issues) 中报告问题，包含：

- 详细的问题描述
- 复现步骤
- 预期行为 vs 实际行为
- 环境信息（操作系统、Node.js 版本等）
- 相关日志或错误信息

---

## 📚 参考资源

### 官方文档

- [OpenClaw GitHub](https://github.com/junge-ai/openclaw) - OpenClaw 源码和文档
- [飞书开放平台](https://open.feishu.cn/) - 飞书应用开发平台
- [飞书官方插件文档](https://www.feishu.cn/content/article/7613711414611463386) - 官方插件使用教程
- [Claude Code](https://claude.com/claude-code) - Claude Code 官方网站

### 相关教程

- [@jungeAGI 的多 Agent 实践](https://github.com/junge-ai/openclaw) - 12 个 AI 员工实战案例
- [飞书开放平台文档](https://open.feishu.cn/document) - 完整的飞书 API 文档

---

## ⚖️ 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 🌟 Star History

如果这个项目对你有帮助，请给个 ⭐ Star 支持一下！

---

## 📮 联系方式

- **GitHub**: [@xue-feng-bai](https://github.com/xue-feng-bai)
- **Issues**: [提交问题](https://github.com/xue-feng-bai/openclaw-multi-agent-setup/issues)

---

## 💖 致谢

感谢以下开源项目和社区：

- [OpenClaw](https://github.com/junge-ai/openclaw) - 强大的 AI Agent 框架
- [飞书开放平台](https://open.feishu.cn/) - 优秀的协作平台
- [Claude Code](https://claude.com/claude-code) - 革命性的 AI 编程助手

---

<div align="center">

**让 OpenClaw AI Agent 更好地为你工作！** 🚀

[⬆ 返回顶部](#-openclaw-multi-agent-配置指南-skill)

</div>
