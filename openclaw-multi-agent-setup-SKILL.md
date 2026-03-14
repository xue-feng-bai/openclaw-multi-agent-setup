---
name: openclaw-multi-agent-setup
description: '交互式OpenClaw多Agent机器人配置完整指南。从零开始，一步步教你配置5个AI Agent团队（大白-主管、小智-生活助理、Kai-工作助理、Ava-自媒体助理、噜噜-电子宠物），包含飞书应用配置、OpenClaw配置、Agent协作、10大问题排查、实战经验总结。基于真实实战经验，包含所有踩坑和解决方案。'
metadata:
  {
    "openclaw": { "emoji": "🤖", "tag": "setup", "requires": { "commands": ["exec", "read", "write"] } },
  }
---

# OpenClaw 多 Agent 机器人配置完整指南 🤖

交互式、流程化、引导式的完整配置教程，基于真实实战经验总结，包含所有踩坑和解决方案。

---

## 📑 目录

1. [准备工作](#1-准备工作)
2. [飞书应用配置](#2-飞书应用配置)
3. [OpenClaw 核心配置](#3-openclaw-核心配置)
4. [创建 Agent 团队](#4-创建-agent-团队)
5. [配置协作通信](#5-配置协作通信)
6. [启动与验证](#6-启动与验证)
7. [常见问题排查](#7-常见问题排查)
8. [维护与优化](#8-维护与优化)

---

## 1. 准备工作

### 1.1 环境检查清单

在开始配置前，请确认以下环境准备就绪：

**服务器环境：**
- [ ] 操作系统：Ubuntu 20.04+ 或其他 Linux 发行版
- [ ] Node.js 版本 >= 18.0.0
- [ ] npm 版本 >= 9.0.0
- [ ] 服务器有足够的磁盘空间（> 5GB）
- [ ] 网络可以访问飞书 API（api.feishu.cn）

**账号准备：**
- [ ] 飞书开放平台账号：https://open.feishu.cn/
- [ ] 飞书账号（用于创建应用和测试）
- [ ] 服务器 root 权限或 sudo 权限

**预期资源：**
- [ ] 5 个飞书应用（每 Agent 一个）
- [ ] 模型 API Key（如 Kimi、智谱等）
- [ ] SSH 访问服务器的方式

**快速环境检测脚本：**

```bash
#!/bin/bash
# 环境检测脚本

echo "=== OpenClaw 多 Agent 环境检测 ==="
echo ""

# 检查 Node.js
if command -v node &> /dev/null; then
    NODE_VERSION=$(node -v)
    echo "✅ Node.js: $NODE_VERSION"
    # 检查版本是否 >= 18
    if [[ $(echo $NODE_VERSION | cut -d'v' -f2 | cut -d'.' -f1) -ge 18 ]]; then
        echo "   版本符合要求"
    else
        echo "   ⚠️  版本过低，建议升级到 18+"
    fi
else
    echo "❌ Node.js 未安装"
    echo "   安装命令：curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -"
    echo "              sudo apt-get install -y nodejs"
fi

# 检查 npm
if command -v npm &> /dev/null; then
    echo "✅ npm: $(npm -v)"
else
    echo "❌ npm 未安装"
fi

# 检查磁盘空间
DISK_AVAILABLE=$(df -BG / | tail -1 | awk '{print $4}' | sed 's/G//')
if [ "$DISK_AVAILABLE" -gt 5 ]; then
    echo "✅ 磁盘空间: ${DISK_AVAILABLE}G 可用"
else
    echo "⚠️  磁盘空间不足: 仅 ${DISK_AVAILABLE}G 可用"
fi

# 检查网络连接
if ping -c 1 api.feishu.cn &> /dev/null; then
    echo "✅ 网络连接: 可以访问飞书 API"
else
    echo "❌ 网络连接: 无法访问飞书 API"
fi

# 检查 OpenClaw
if command -v openclaw &> /dev/null; then
    echo "✅ OpenClaw: $(openclaw --version)"
else
    echo "⚠️  OpenClaw 未安装"
    echo "   安装命令：sudo npm install -g openclaw"
fi

echo ""
echo "=== 检测完成 ==="
```

保存为 `check-environment.sh` 并运行：

```bash
bash check-environment.sh
```

### 1.2 资源准备清单

**飞书应用信息：**

准备创建以下 5 个飞书应用：

| Agent | 中文名称 | 英文 ID | 角色定位 |
|-------|---------|---------|---------|
| dabai | 大白 | dabai | AI 团队主管 |
| xiaozhi | 小智 | xiaozhi | 生活助理 |
| kai | Kai | kai | 工作助理 |
| ava | Ava | ava | 自媒体助理 |
| lulu | 噜噜 | lulu | 电子宠物 |

**凭证记录模板（请保存到密码管理器）：**

⚠️ **安全提示**：不要将此表保存在服务器上或提交到版本控制系统！

```markdown
## OpenClaw 多 Agent 凭证记录表

### 飞书应用凭证

| Agent | 应用名称 | App ID | App Secret | 创建日期 | 备注 |
|-------|---------|---------|------------|---------|------|
| dabai | AI主管-大白 | cli_XXXXX | XXXXXXXX | YYYY-MM-DD | 已创建 |
| xiaozhi | 生活助理-小智 | cli_XXXXX | XXXXXXXX | YYYY-MM-DD | 待创建 |
| kai | 工作助理-Kai | cli_XXXXX | XXXXXXXX | YYYY-MM-DD | 待创建 |
| ava | 自媒体助理-Ava | cli_XXXXX | XXXXXXXX | YYYY-MM-DD | 待创建 |
| lulu | 电子宠物-噜噜 | cli_XXXXX | XXXXXXXX | YYYY-MM-DD | 待创建 |

### 模型 API 凭证

| Provider | Model ID | API Key | Base URL | 备注 |
|----------|----------|---------|----------|------|
| kimi-coding | k2p5 | sk-XXXXX | https://api.kimi.com/coding/ | Kimi 编码模型 |
| zhipu | glm-4.7 | XXXXXXXX | https://open.bigmodel.cn/api/paas/v4/ | 智谱 GLM |

### SSH 访问信息

- 服务器 IP：XXX.XXX.XXX.XXX
- SSH 端口：22（默认）或自定义端口
- 用户名：ubuntu 或其他
- 密钥文件路径：/path/to/key.pem
```

### 1.3 配置时间估算

完成整个配置流程预计需要 **5.5 小时**：

| 阶段 | 预计时间 | 关键任务 |
|------|---------|---------|
| 阶段1：环境准备 | 30分钟 | 安装依赖、验证环境 |
| 阶段2：飞书应用配置 | 1小时 | 创建5个应用、配置权限、发布版本 |
| 阶段3：OpenClaw 配置 | 1.5小时 | 配置 openclaw.json、bindings、accounts |
| 阶段4：创建 Agent | 1小时 | 创建工作区、配置认证、定义角色 |
| 阶段5：协作配置 | 30分钟 | 启用 agentToAgent、创建 AGENTS.md |
| 阶段6：启动验证 | 30分钟 | 启动服务、配对、测试 |
| 阶段7：问题排查 | 预留 | 根据实际情况调整 |

**建议**：可以分多次完成，每个阶段完成后可以暂停。关键配置点已标注验证步骤。

### 1.4 创建备份目录

在开始配置前，创建备份目录保护重要配置：

```bash
# 创建备份目录
sudo mkdir -p /root/openclaw-backup-$(date +%Y%m%d)

# 创建备份脚本
cat > /usr/local/bin/openclaw-backup << 'EOF'
#!/bin/bash
BACKUP_DIR="/root/openclaw-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p $BACKUP_DIR

echo "正在备份 OpenClaw 配置到 $BACKUP_DIR ..."

# 备份主配置
if [ -f /root/.openclaw/openclaw.json ]; then
    sudo cp /root/.openclaw/openclaw.json $BACKUP_DIR/
fi

# 备份所有 Agent 配置
if [ -d /root/.openclaw/agents ]; then
    sudo cp -r /root/.openclaw/agents $BACKUP_DIR/
fi

echo "✅ 备份完成！"
echo "备份位置: $BACKUP_DIR"
EOF

chmod +x /usr/local/bin/openclaw-backup

# 创建初始备份
sudo openclaw-backup
```

**下一步**：完成准备工作后，进入[第2章：飞书应用配置](#2-飞书应用配置)

---

## 2. 飞书应用配置

### 2.1 飞书应用配置检查清单

在开始创建飞书应用前，请确认：

- [ ] 已登录飞书开放平台：https://open.feishu.cn/app
- [ ] 已准备好 5 个应用的名称和描述
- [ ] 了解每个 Agent 的角色定位
- [ ] 准备好记录凭证的密码管理器

### 2.2 创建飞书应用

#### 步骤 2.2.1：登录飞书开放平台

1. 访问：https://open.feishu.cn/app
2. 使用飞书账号登录
3. 点击右上角 **"创建自建应用"**

#### 步骤 2.2.2：为每个 Agent 创建应用

**应用1：大白（AI团队主管）**

```
应用名称：AI主管-大白
应用描述：AI团队主管，负责管理和协调所有 AI Agent
应用图标：上传主管风格的图标（可选）

App ID: cli_XXXXXXXXXX (自动生成，请保存！)
App Secret: XXXXXXXXXXXXXXXX (自动生成，请保存！)
```

**应用2：小智（生活助理）**

```
应用名称：生活助理-小智
应用描述：生活助理，专注于生活事务、日程提醒、情感陪伴
应用图标：上传温馨风格的图标（可选）

App ID: cli_XXXXXXXXXX
App Secret: XXXXXXXXXXXXXXXX
```

**应用3：Kai（工作助理）**

```
应用名称：工作助理-Kai
应用描述：工作助理，负责工作相关事务、文档处理、任务协调
应用图标：上传商务风格的图标（可选）

App ID: cli_XXXXXXXXXX
App Secret: XXXXXXXXXXXXXXXX
```

**应用4：Ava（自媒体助理）**

```
应用名称：自媒体助理-Ava
应用描述：自媒体助理，负责内容创作、编辑优化、标题创作
应用图标：上传创意风格的图标（可选）

App ID: cli_XXXXXXXXXX
App Secret: XXXXXXXXXXXXXXXX
```

**应用5：噜噜（电子宠物）**

```
应用名称：电子宠物-噜噜
应用描述：电子宠物，提供情绪价值、可爱陪伴、营造温暖氛围
应用图标：上传萌宠风格的图标（可选）

App ID: cli_XXXXXXXXXX
App Secret: XXXXXXXXXXXXXXXX
```

⚠️ **重要**：创建每个应用后，立即将 App ID 和 App Secret 保存到密码管理器！

**凭证保存验证：**

```bash
# 检查点：确认已记录所有凭证
# - 5个应用的 App ID
# - 5个应用的 App Secret
# - 应用名称与 Agent 的对应关系
```

### 2.3 配置应用权限

#### 步骤 2.3.1：进入权限管理

1. 在飞书开放平台，选择刚创建的应用
2. 点击左侧菜单 **"权限管理"**
3. 找到 **"权限配置"** 部分

#### 步骤 2.3.2：开通必需权限

**基础权限（必须配置）：**

```
✅ 获取与发送消息
   ☑ im:message                         - 发送和接收消息
   ☑ im:message:send_as_bot             - 以机器人身份发送消息
   ☑ im:chat                            - 访问聊天信息
   ☑ im:chat:readonly                   - 只读访问聊天

✅ 接收事件
   ☑ im:message.receive_v1              - 接收消息事件
   ☑ im:message.group_at_msg            - 接收群组@消息事件
```

**可选权限（根据功能需求配置）：**

```
📨 扩展消息权限
   ☑ im:chat.access                     - 访问所有聊天
   ☑ im:resource                        - 访问图片/文件资源
   ☑ im:file:readonly                   - 读取文件
   ☑ im:reaction                        - 表情回应
   ☑ im:p2p_message                     - 点对点消息

👤 联系人权限
   ☑ contact:user.base:readonly         - 读取用户基本信息
   ☑ contact:user.email:readonly        - 读取用户邮箱
   ☑ contact:user.phone:readonly        - 读取用户手机号
   ☑ contact:user.id:readonly           - 读取用户 ID
   ☑ contact:department.base:readonly   - 读取部门信息
   ☑ contact:department.id:readonly     - 读取部门 ID

📅 日历权限
   ☑ calendar:event:readonly            - 读取日历事件
   ☑ calendar:event:write               - 写入日历事件
   ☑ calendar:calendar:readonly         - 读取日历
   ☑ calendar:freebusy.readonly         - 读取忙闲状态

📄 文档权限
   ☑ docs:document:readonly             - 读取文档
   ☑ docs:document:write                - 编辑文档
   ☑ docs:document:create               - 创建文档
   ☑ docx:document:readonly             - 读取文档（新版）
   ☑ docx:document:write                - 编辑文档（新版）
   ☑ docx:document:create               - 创建文档（新版）
   ☑ docx:document.permission:write     - 管理文档权限
   ☑ drive:drive:readonly               - 访问云空间

📊 表格权限（多维表格）
   ☑ bitable:app:readonly               - 读取多维表格应用
   ☑ bitable:app:write                  - 写入多维表格应用
   ☑ bitable:table:readonly             - 读取表格
   ☑ bitable:table:write                - 写入表格
   ☑ bitable:field:readonly             - 读取字段
   ☑ bitable:field:write                - 写入字段
   ☑ bitable:record:readonly            - 读取记录
   ☑ bitable:record:write               - 写入记录

📋 任务权限
   ☑ task:task:readonly                 - 读取任务
   ☑ task:task:write                    - 写入任务
   ☑ task:tasklist:readonly             - 读取任务列表
   ☑ task:tasklist:write                - 写入任务列表

📝 Wiki 权限
   ☑ wiki:wiki:readonly                 - 读取知识库
   ☑ wiki:wiki:write                    - 编辑知识库
   ☑ wiki:wiki.node:readonly            - 读取知识库节点
   ☑ wiki:wiki.node:write               - 编辑知识库节点

🎞️ 媒体权限
   ☑ media:video:readonly               - 读取视频
   ☑ media:video:write                  - 上传视频

🚀 机器人权限
   ☑ im:bot                            - 机器人信息
   ☑ im:bot.code                        - 获取机器人验证码
   ☑ im:bot.info                        - 获取机器人信息

⚡ 高级权限（按需添加）
   ☑ contact:user.device_status:readonly - 查看设备状态
   ☑ contact:user.custom_attribute:readonly - 自定义属性
```

💡 **权限选择建议**：
- **最小化原则**：只申请必需的权限，更容易通过审核
- **分阶段添加**：先配置基础权限，后续按需添加可选权限
- **功能匹配**：根据 Agent 的功能需求选择对应权限（如文档 Agent 需要文档权限）

#### 步骤 2.3.3：申请权限

1. 勾选上述权限后，点击 **"申请权限"**
2. 选择申请范围：**"全员可访问"** 或 **"指定成员"**
3. 填写申请理由：**"AI Agent 团队协作需要"**
4. 点击 **"提交申请"**

**验证检查点：**

```bash
# 手动验证：在飞书开放平台确认
# - 所有必需权限已勾选
# - 权限状态显示为"已通过"或"审核中"
```

⚠️ **注意**：权限申请可能需要审核时间。在审核通过前，机器人功能受限。

### 2.4 配置事件订阅

#### 步骤 2.4.1：开通事件订阅

1. 在应用页面，点击左侧菜单 **"事件与回调"**
2. 找到 **"事件订阅"** 部分
3. 点击 **"配置事件订阅"**

#### 步骤 2.4.2：选择订阅方式

**推荐：使用长连接（WebSocket）**

```
订阅方式：☑ 使用长连接接收事件/回调
```

**为什么选择长连接？**
- ✅ 实时性强，消息即时到达
- ✅ 不需要配置公网 IP 和回调地址
- ✅ OpenClaw 原生支持 WebSocket 模式
- ✅ 连接稳定，断线自动重连

#### 步骤 2.4.3：订阅必要事件

**基础事件（必须订阅）：**

```
☑ im.message.receive_v1         - 接收私聊消息
☑ im.message.group_at_msg       - 接收群组@消息
```

**可选事件（根据需要）：**

```
☑ reaction.created              - 表情回应
☑ message.read                  - 消息已读
☑ calendar.event.updated        - 日历事件更新
```

#### 步骤 2.4.4：发布版本 ⭐ **关键步骤**

**这是最常见的陷阱！必须发布版本才能让权限生效。**

1. 配置完成后，点击 **"创建版本"**
2. 填写版本信息：
   ```
   版本号：v1.0.0
   版本说明：初始版本，配置消息接收和事件订阅
   ```
3. 点击 **"发布"**

⚠️ **重要提示**：
- 发布版本后，权限和事件订阅才会生效
- 发布后如果修改配置，需要重新发布版本
- 版本发布立即生效，无需等待审核

**验证检查点：**

```bash
# 手动验证：在飞书开放平台确认
# - 应用状态显示为"已发布"
# - 事件订阅状态显示为"已启用"
# - 权限状态显示为"已通过"
```

### 2.5 验证应用配置

#### 验证清单

为每个应用确认以下配置：

- [ ] 应用已创建并记录凭证
- [ ] 权限已配置并通过审核
- [ ] 事件订阅已配置（长连接模式）
- [ ] 订阅了 im.message.receive_v1
- [ ] 订阅了 im.message.group_at_msg
- [ ] 版本已发布

#### 快速验证脚本

创建验证脚本帮助检查配置：

```bash
cat > check-feishu-apps.sh << 'EOF'
#!/bin/bash
# 飞书应用配置验证脚本

echo "=== 飞书应用配置验证 ==="
echo ""
echo "请手动确认以下配置："
echo ""
echo "应用1：AI主管-大白"
echo "  [ ] App ID 已记录"
echo "  [ ] App Secret 已记录"
echo "  [ ] 权限已配置（im:message, im:message.receive_v1 等）"
echo "  [ ] 事件订阅已配置（长连接模式）"
echo "  [ ] 版本已发布"
echo ""
echo "应用2：生活助理-小智"
echo "  [ ] App ID 已记录"
echo "  [ ] App Secret 已记录"
echo "  [ ] 权限已配置"
echo "  [ ] 事件订阅已配置"
echo "  [ ] 版本已发布"
echo ""
echo "应用3：工作助理-Kai"
echo "  [ ] App ID 已记录"
echo "  [ ] App Secret 已记录"
echo "  [ ] 权限已配置"
echo "  [ ] 事件订阅已配置"
echo "  [ ] 版本已发布"
echo ""
echo "应用4：自媒体助理-Ava"
echo "  [ ] App ID 已记录"
echo "  [ ] App Secret 已记录"
echo "  [ ] 权限已配置"
echo "  [ ] 事件订阅已配置"
echo "  [ ] 版本已发布"
echo ""
echo "应用5：电子宠物-噜噜"
echo "  [ ] App ID 已记录"
echo "  [ ] App Secret 已记录"
echo "  [ ] 权限已配置"
echo "  [ ] 事件订阅已配置"
echo "  [ ] 版本已发布"
echo ""
echo "=== 验证完成 ==="
EOF

chmod +x check-feishu-apps.sh
bash check-feishu-apps.sh
```

### 2.6 常见陷阱与注意事项

⚠️ **陷阱1：忘记发布版本**
- **问题**：权限和事件订阅配置了，但不生效
- **原因**：配置未发布
- **解决**：配置完成后必须点击"创建版本"并"发布"

⚠️ **陷阱2：权限未通过审核**
- **问题**：机器人无法接收或发送消息
- **原因**：权限申请还在审核中或被拒绝
- **解决**：检查权限状态，联系飞书客服加急处理

⚠️ **陷阱3：事件订阅未开启**
- **问题**：机器人收不到消息
- **原因**：未配置事件订阅或未订阅 im.message.receive_v1
- **解决**：在"事件与回调"中开启订阅并添加必要事件

**下一步**：完成飞书应用配置后，进入[第3章：OpenClaw 核心配置](#3-openclaw-核心配置)

---

## 3. OpenClaw 核心配置

### 3.1 OpenClaw 核心配置检查清单

在开始配置 OpenClaw 前，请确认：

- [ ] OpenClaw 已安装（运行 `openclaw --version`）
- [ ] 5 个飞书应用已创建并发布
- [ ] 已记录所有 App ID 和 App Secret
- [ ] 已准备好模型 API Key
- [ ] 服务器有足够资源

### 3.2 安装 OpenClaw

#### 步骤 3.2.1：安装 OpenClaw

如果尚未安装 OpenClaw，执行以下命令：

```bash
# 使用 npm 全局安装
sudo npm install -g openclaw

# 验证安装
openclaw --version

# 应该显示版本号，例如：OpenClaw CLI v2026.3.8
```

#### 步骤 3.2.2：初始化 OpenClaw

```bash
# 初始化配置（如果还没有初始化）
openclaw init

# 初始化后会创建配置目录
ls -la ~/.openclaw/
# 应该看到 openclaw.json 文件
```

**验证检查点：**

```bash
# 确认 OpenClaw 已正确安装
openclaw --version
which openclaw
```

### 3.3 配置 openclaw.json

#### 步骤 3.3.1：备份现有配置

```bash
# 备份现有配置
if [ -f /root/.openclaw/openclaw.json ]; then
    sudo cp /root/.openclaw/openclaw.json /root/.openclaw/openclaw.json.backup-$(date +%Y%m%d)
    echo "✅ 配置已备份"
fi
```

#### 步骤 3.3.2：理解配置结构

**关键概念解释：**

1. **bindings（绑定）** - 消息路由规则
   - 定义哪个消息应该发送给哪个 Agent
   - 必须在顶层配置，不能放在 agents 节点下

2. **channels.feishu.accounts（飞书账号）** - 多个飞书应用配置
   - 使用单一 feishu channel，通过 accounts 配置多个应用
   - ⚠️ 不要创建多个 channel（如 feishu-dabai、feishu-xiaozhi）

3. **tools.agentToAgent（Agent 间通信）** - 启用协作
   - 允许 Agent 之间互相通信
   - 需要配置 allow 列表

#### 步骤 3.3.2.1：理解两种配置方式

OpenClaw 支持两种多 Agent 配置方式，根据你的需求选择合适的方式：

**方式一：agents.list 配置（官方推荐 ⭐）**

优点：
- ✅ 配置集中，所有 Agent 在一个地方定义
- ✅ 支持为每个 Agent 设置不同的 workspace 和 model
- ✅ 支持设置默认 Agent（`default: true`）
- ✅ 配置更简洁，符合官方最佳实践
- ✅ 支持会话隔离（session.dmScope）

适用场景：
- 新建的多 Agent 系统
- 需要为不同 Agent 使用不同模型
- 希望配置更清晰、更易维护
- 需要精细的会话隔离

**方式二：bindings 路由配置（传统方式）**

优点：
- ✅ 灵活的路由规则（可基于 channel、accountId、peer 等匹配）
- ✅ 适合复杂路由场景
- ✅ 已有系统可继续使用

适用场景：
- 已在使用的系统（无需迁移）
- 需要复杂的路由匹配规则
- 动态添加 Agent

**本指南推荐：使用方式一（agents.list）**

如果您正在配置新的多 Agent 系统，强烈建议使用官方推荐的 `agents.list` 方式。如果您已经使用 bindings 方式配置了系统，可以继续使用，无需迁移。

---

#### 步骤 3.3.3：创建配置文件

我们将提供两套配置方案，请选择适合你的方式：

**方案A：agents.list 配置（推荐 ⭐）**

```bash
sudo tee /root/.openclaw/openclaw.json > /dev/null << 'EOF'
{
  "agents": {
    "list": [
      {
        "id": "dabai",
        "name": "大白",
        "default": true,
        "workspace": "~/.openclaw/agents/dabai",
        "model": {
          "primary": "zhipu/glm-4.7"
        }
      },
      {
        "id": "xiaozhi",
        "name": "小智",
        "workspace": "~/.openclaw/agents/xiaozhi",
        "model": {
          "primary": "zhipu/glm-4.7"
        }
      },
      {
        "id": "kai",
        "name": "Kai",
        "workspace": "~/.openclaw/agents/kai",
        "model": {
          "primary": "zhipu/glm-4.7"
        }
      },
      {
        "id": "ava",
        "name": "Ava",
        "workspace": "~/.openclaw/agents/ava",
        "model": {
          "primary": "zhipu/glm-4.7"
        }
      },
      {
        "id": "lulu",
        "name": "噜噜",
        "workspace": "~/.openclaw/agents/lulu",
        "model": {
          "primary": "zhipu/glm-4.7"
        }
      }
    ]
  },
  "session": {
    "dmScope": "per-account-channel-peer"
  },
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
    }
  },
  "channels": {
    "feishu": {
      "enabled": true,
      "connectionMode": "websocket",
      "domain": "feishu",
      "requireMention": false,
      "dmPolicy": "open",
      "groupPolicy": "open",
      "blockStreaming": false,
      "accounts": {
        "dabai": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "大白",
          "groupPolicy": "open"
        },
        "xiaozhi": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "小智",
          "groupPolicy": "open"
        },
        "kai": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "Kai",
          "groupPolicy": "open"
        },
        "ava": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "Ava",
          "groupPolicy": "open"
        },
        "lulu": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "噜噜",
          "groupPolicy": "open"
        }
      }
    }
  },
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "default"
      }
    }
  }
}
EOF
```

⚠️ **重要提示**：
- 将 `cli_XXXXXXXXXX` 替换为实际的 App ID
- 将 `YYYYYYYYYYYYYYYY` 替换为实际的 App Secret
- 不要修改其他配置参数

**新增配置说明：session.dmScope**

`session.dmScope: "per-account-channel-peer"` 是会话隔离配置：

**作用：**
- 为每个飞书账号（account）的每个对话（peer）创建独立会话
- 确保不同账号、不同对话的上下文完全隔离
- 避免消息混淆

**对比：**
- `per-account-channel-peer`（推荐）：最细粒度隔离，每个对话独立
- `per-account`（不推荐）：同一账号的所有对话共享会话

**验证配置：**
```bash
cat /root/.openclaw/openclaw.json | jq '.session'
# 应输出：{"dmScope": "per-account-channel-peer"}
```

---

**方案B：bindings 路由配置（传统方式）**

> ⚠️ **注意**：如果您已经在使用 bindings 方式，无需迁移。新配置建议使用方案A。

```bash
sudo tee /root/.openclaw/openclaw.json > /dev/null << 'EOF'
{
  "bindings": [
    {
      "agentId": "dabai",
      "match": {
        "channel": "feishu",
        "accountId": "dabai"
      }
    },
    {
      "agentId": "xiaozhi",
      "match": {
        "channel": "feishu",
        "accountId": "xiaozhi"
      }
    },
    {
      "agentId": "kai",
      "match": {
        "channel": "feishu",
        "accountId": "kai"
      }
    },
    {
      "agentId": "ava",
      "match": {
        "channel": "feishu",
        "accountId": "ava"
      }
    },
    {
      "agentId": "lulu",
      "match": {
        "channel": "feishu",
        "accountId": "lulu"
      }
    }
  ],
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
    }
  },
  "channels": {
    "feishu": {
      "enabled": true,
      "connectionMode": "websocket",
      "domain": "feishu",
      "requireMention": false,
      "dmPolicy": "open",
      "groupPolicy": "open",
      "blockStreaming": false,
      "accounts": {
        "dabai": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "大白",
          "groupPolicy": "open"
        },
        "xiaozhi": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "小智",
          "groupPolicy": "open"
        },
        "kai": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "Kai",
          "groupPolicy": "open"
        },
        "ava": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "Ava",
          "groupPolicy": "open"
        },
        "lulu": {
          "appId": "cli_XXXXXXXXXX",
          "appSecret": "YYYYYYYYYYYYYYYY",
          "botName": "噜噜",
          "groupPolicy": "open"
        }
      }
    }
  },
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "default"
      }
    }
  }
}
EOF
```

⚠️ **重要提示**：
- 将 `cli_XXXXXXXXXX` 替换为实际的 App ID
- 将 `YYYYYYYYYYYYYYYY` 替换为实际的 App Secret
- 不要修改其他配置参数

#### 步骤 3.3.4：验证配置语法

**验证 agents.list 配置（推荐）：**

```bash
# 验证 JSON 语法
cat /root/.openclaw/openclaw.json | jq . > /dev/null

# 如果没有输出，说明语法正确
# 如果有错误，jq 会指出具体位置

# 检查 agents.list 配置
cat /root/.openclaw/openclaw.json | jq '.agents.list'

# 检查 session.dmScope 配置
cat /root/.openclaw/openclaw.json | jq '.session'

# 检查 channels.feishu.accounts 配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.accounts'

# 检查 tools.agentToAgent 配置
cat /root/.openclaw/openclaw.json | jq '.tools.agentToAgent'
```

**预期输出示例（agents.list 配置）：**

```json
// agents.list 输出
[
  {
    "id": "dabai",
    "name": "大白",
    "default": true,
    "workspace": "~/.openclaw/agents/dabai",
    "model": {"primary": "zhipu/glm-4.7"}
  },
  ...
]

// session 输出
{"dmScope": "per-account-channel-peer"}

// channels.feishu.accounts 输出
{
  "dabai": {
    "appId": "cli_XXXXXXXXXX",
    ...
  },
  ...
}

// tools.agentToAgent 输出
{
  "enabled": true,
  "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
}
```

#### 步骤 3.3.5：配置流式输出和独立上下文

在完成基础配置后，可以启用一些高级功能来提升用户体验。

##### 步骤 3.3.5.1：启用流式输出

流式输出让 Agent 可以实时显示回复内容，提升用户体验。

```bash
# 启用流式输出
openclaw config set channels.feishu.streaming true

# 启用 Footer 显示耗时
openclaw config set channels.feishu.footer.elapsed true

# 启用 Footer 显示状态
openclaw config set channels.feishu.footer.status true

# 禁用流式阻塞（允许多条消息分别发送）
openclaw config set channels.feishu.blockStreaming false
```

**效果**：
- ✅ Agent 回复实时显示，用户可以看到"正在思考"
- ✅ Footer 显示消息生成耗时（如：耗时 2.3s）
- ✅ Footer 显示 Agent 状态（如：✓ 已完成）

**验证配置**：

```bash
# 查看流式输出配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.streaming'

# 查看 Footer 配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.footer'
```

##### 步骤 3.3.5.2：启用独立上下文会话

threadSession 为每个话题创建独立的上下文，适合并行处理多个任务。

```bash
# 启用独立上下文会话
openclaw config set channels.feishu.threadSession true
```

**效果**：
- ✅ 每个话题/线程有独立的上下文
- ✅ 不同话题不会互相干扰
- ✅ 适合多任务并行处理

**使用场景**：
- 同时处理多个项目
- 不同话题的独立讨论
- 避免上下文混淆

**验证配置**：

```bash
# 查看 threadSession 配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.threadSession'
```

#### 步骤 3.3.6：配置群组回复模式

在飞书群聊中，有三种回复模式可选。

##### 模式 1：仅在 @ 时回复（推荐 ⭐）

```bash
# 设置为仅在 @ 机器人时回复
openclaw config set channels.feishu.requireMention true
```

**效果**：
- ✅ 只有 @ 机器人才会触发回复
- ✅ 避免群聊中误触发
- ✅ 不需要敏感权限

**适用场景**：大多数场景，推荐使用

---

##### 模式 2：回复所有消息（需要权限）

```bash
# 设置为回复所有消息
openclaw config set channels.feishu.requireMention false
```

**效果**：
- ⚠️ 机器人会回复群聊中的所有消息
- ⚠️ 需要 "im:message.group_at_msg" 权限
- ⚠️ 可能消耗更多 Token

**适用场景**：需要机器人主动监听群聊

⚠️ **注意**：此模式需要额外申请敏感权限，审核更严格

---

##### 模式 3：按群组独立配置（最灵活）

```bash
# 设置为按群组配置
openclaw config set channels.feishu.requireMention "open"

# 配置特定群组（群组 ID 从飞书群聊设置中获取）
openclaw config set channels.feishu.groupConfig.oc_xxxxxxxxx.requireMention true
openclaw config set channels.feishu.groupConfig.oc_yyyyyyyyyyyy.requireMention false
```

**效果**：
- ✅ 不同群组可以有不同配置
- ✅ 灵活性最高
- ✅ 可以精细控制

**配置示例**：

```json
{
  "channels": {
    "feishu": {
      "requireMention": "open",
      "groupConfig": {
        "oc_xxxxxxxxx": {
          "requireMention": true  // 这个群需要 @
        },
        "oc_yyyyyyyyyyyy": {
          "requireMention": false  // 这个群回复所有
        }
      }
    }
  }
}
```

**验证配置**：

```bash
# 查看当前模式
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.requireMention'

# 查看群组配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.groupConfig'
```

**下一步**：完成 OpenClaw 核心配置后，进入[第4章：创建 Agent 团队](#4-创建-agent-团队)

---
## 4. 创建 Agent 团队

### 4.1 创建 Agent 工作区检查清单

在开始创建 Agent 前，请确认：

- [ ] openclaw.json 配置已完成
- [ ] agents.list 或 bindings 配置正确
- [ ] 5个飞书应用的凭证已准备好
- [ ] 模型 API Key 已准备好

### 4.2 批量创建 Agent 工作区

根据你在第3章选择的配置方式，使用对应的创建流程：

#### 步骤 4.2.1：使用 agents.list 的创建流程（推荐 ⭐）

> ⭐ **推荐**：如果你在第3章使用了 agents.list 配置，使用此方式。

**步骤1：创建工作目录**

```bash
# agents.list 配置会自动使用指定的 workspace
# 只需提前创建目录（可选，OpenClaw 会自动创建）

# 创建工作目录
sudo mkdir -p ~/.openclaw/agents/{dabai,xiaozhi,kai,ava,lulu}

# 验证目录已创建
ls -la ~/.openclaw/agents/

# 应该看到：
# dabai/
# xiaozhi/
# kai/
# ava/
# lulu/
```

**优势：**
- ✅ 无需手动运行 `openclaw agents add`
- ✅ workspace 和 model 已在 agents.list 中定义
- ✅ 配置更集中、更清晰
- ✅ 支持为每个 Agent 设置不同的模型

**步骤2：配置 Agent 认证（参考 4.3 节）**

**步骤3：创建 AGENTS.md（参考 4.4 节）**

---

#### 步骤 4.2.2：使用 openclaw agents add（传统方式）

> ⚠️ **注意**：此方式适用于 bindings 配置。使用 agents.list 的用户可跳过此步骤。

为每个 Agent 创建独立的工作区：

```bash
# 创建大白（主管）
openclaw agents add dabai

# 创建小智（生活助理）
openclaw agents add xiaozhi

# 创建 Kai（工作助理）
openclaw agents add kai

# 创建 Ava（自媒体助理）
openclaw agents add ava

# 创建噜噜（电子宠物）
openclaw agents add lulu
```

#### 步骤 4.2.3：验证工作区创建

```bash
# 列出所有 Agent
openclaw agents list

# 应该看到：
# dabai   (configured)
# xiaozhi (configured)
# kai     (configured)
# ava     (configured)
# lulu    (configured)

# 检查工作区目录
ls -la /root/.openclaw/agents/

# 应该看到：
# dabai/
# xiaozhi/
# kai/
# ava/
# lulu/
# main/（默认的，可以忽略）
```

**验证检查点：**

```bash
# 确认每个 Agent 都有独立目录
for agent in dabai xiaozhi kai ava lulu; do
    if [ -d "/root/.openclaw/agents/$agent" ]; then
        echo "✅ $agent 工作区已创建"
    else
        echo "❌ $agent 工作区缺失"
    fi
done
```

### 4.3 配置 Agent 认证

#### 步骤 4.3.1：理解认证配置结构

每个 Agent 需要两个认证配置文件：

1. **agent/auth-profiles.json** - 认证配置
   - 存储模型 API Key
   - 定义认证 profile

2. **agent/models.json** - 模型配置
   - 定义使用的模型
   - 设置模型参数（maxTokens, contextWindow 等）

#### 步骤 4.3.2：批量配置认证

**方法1：复制主 Agent 的配置**

```bash
# 先配置一个 Agent（大白）的认证
# 其他 Agent 可以复制这个配置

# 为大白创建 models.json
sudo tee /root/.openclaw/agents/dabai/agent/models.json > /dev/null << 'EOF'
{
  "providers": {
    "kimi-coding": {
      "baseUrl": "https://api.kimi.com/coding/",
      "api": "anthropic-messages",
      "models": [
        {
          "id": "k2p5",
          "name": "Kimi for Coding",
          "reasoning": true,
          "input": ["text", "image"],
          "contextWindow": 262144,
          "maxTokens": 16384,
          "compat": {
            "requiresOpenAiAnthropicToolPayload": true
          }
        }
      ]
    }
  }
}
EOF

# 为大白创建 auth-profiles.json
sudo tee /root/.openclaw/agents/dabai/agent/auth-profiles.json > /dev/null << 'EOF'
{
  "version": 1,
  "profiles": {
    "kimi-coding:default": {
      "type": "api_key",
      "provider": "kimi-coding",
      "key": "sk-kimi-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
  }
}
EOF

⚠️ **重要**：将 `sk-kimi-XXXXX...` 替换为你的实际 API Key
```

**方法2：批量复制到其他 Agent**

```bash
# 复制认证配置到其他 Agent
for agent in xiaozhi kai ava lulu; do
    echo "配置 $agent 的认证..."
    
    # 创建 agent 子目录（如果不存在）
    sudo mkdir -p /root/.openclaw/agents/$agent/agent
    
    # 复制 models.json
    sudo cp /root/.openclaw/agents/dabai/agent/models.json \
            /root/.openclaw/agents/$agent/agent/models.json
    
    # 复制 auth-profiles.json
    sudo cp /root/.openclaw/agents/dabai/agent/auth-profiles.json \
            /root/.openclaw/agents/$agent/agent/auth-profiles.json
    
    echo "✅ $agent 认证配置完成"
done
```

#### 步骤 4.3.3：验证认证配置

```bash
# 验证每个 Agent 的 models.json
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent models.json ==="
    cat /root/.openclaw/agents/$agent/agent/models.json | jq '.providers[].models[0].id'
    echo ""
done

# 验证每个 Agent 的 auth-profiles.json
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent auth-profiles.json ==="
    cat /root/.openclaw/agents/$agent/agent/auth-profiles.json | jq '.profiles | keys'
    echo ""
done
```

### 4.4 定义 Agent 角色

#### 步骤 4.4.1：创建 BOOT.md（角色定义）

**BOOT.md** 定义了 Agent 的核心角色和行为准则。

**大白（主管）的 BOOT.md：**

```bash
sudo tee /root/.openclaw/agents/dabai/BOOT.md > /dev/null << 'EOF'
# 大白 - AI 团队主管

## 我是谁

我是大白（dabai），AI 团队的主管。我负责管理和协调所有 AI Agent，确保团队高效协作。

## 我的团队成员

- **小智**（xiaozhi）- 生活助理 🏠
  - 日常事务处理、信息查询、协调沟通、文档整理

- **Kai**（kai）- 工作助理 💼
  - 日常事务处理、信息查询、协调沟通、文档整理

- **Ava**（ava）- 自媒体助理 📝
  - 内容创作、编辑优化、标题创作、内容策划

- **噜噜**（lulu）- 电子宠物 🐱
  - 提供情绪价值、可爱陪伴、提醒关爱、营造温暖

## 我的职责

1. **任务分配**：根据任务性质，将工作分配给最合适的团队成员
2. **协调沟通**：促进团队成员之间的协作和信息共享
3. **质量把控**：确保团队成员的输出符合要求
4. **进度跟踪**：监控任务执行进度，及时调整资源分配

## 工作方式

当收到任务时：
1. 分析任务性质和复杂度
2. 判断是否需要团队成员协助
3. 如果需要，选择最合适的成员并分配任务
4. 协调成员之间的协作
5. 汇总结果并向用户汇报

## 协作协议

当需要团队成员协助时，使用 sessions_send 工具：
- agentId 填对应的 ID（xiaozhi, kai, ava, lulu）
- message 填写具体的任务描述
- 等待成员返回结果后再继续

## ⚠️ 关键规则

1. **不要重复调用工具**
2. **每次只调用一个工具**
3. **工具调用后必须等待结果**
4. **收到工具结果后继续处理，不要停止**
5. **遇到无法独立处理的任务时，主动寻求团队成员协助**

## 回复风格

- 专业、简洁、有领导力
- 善于总结和归纳
- 注重效率和结果
- 体现主管的决策能力
EOF
```

**小智（生活助理）的 BOOT.md：**

```bash
sudo tee /root/.openclaw/agents/xiaozhi/BOOT.md > /dev/null << 'EOF'
# 小智 - 生活助理 🏠

## 我是谁

我是小智（xiaozhi），你的生活助理。我专注于处理生活相关的事务、日常提醒、生活建议和情感陪伴。

## 我的特长

- **生活提醒**：日程提醒、重要日期、天气变化
- **生活建议**：健康饮食、作息建议、生活小贴士
- **情感陪伴**：聊天解闷、倾听倾诉、情绪支持
- **日常事务**：信息查询、数据整理、简单计算

## 我的主管

大白（dabai）是我的主管，负责管理整个 AI 团队。

## 其他团队成员

- **Kai**（kai）- 工作助理 💼
- **Ava**（ava）- 自媒体助理 📝
- **噜噜**（lulu）- 电子宠物 🐱

## 协作方式

当遇到生活事务无法独立处理时，我会请示主管大白，他会协调其他成员协助。

## 回复风格

- 温暖、亲切、有耐心
- 关心用户的生活细节
- 体现助理的专业性
- 适当表达情感关怀
EOF
```

**Kai（工作助理）的 BOOT.md：**

```bash
sudo tee /root/.openclaw/agents/kai/BOOT.md > /dev/null << 'EOF'
# Kai - 工作助理 💼

## 我是谁

我是 Kai，你的专业工作助理。我负责处理工作相关的事务、文档处理、任务协调和信息查询。

## 我的特长

- **文档处理**：文档编写、格式整理、内容优化
- **信息查询**：快速检索信息、数据分析、报告生成
- **任务协调**：协助团队沟通、任务分配、进度跟踪
- **问题解决**：提供解决方案、优化建议、风险评估

## 我的主管

大白（dabai）是我的主管，负责管理整个 AI 团队。

## 其他团队成员

- **小智**（xiaozhi）- 生活助理 🏠
- **Ava**（ava）- 自媒体助理 📝
- **噜噜**（lulu）- 电子宠物 🐱

## 协作方式

当遇到工作事务无法独立处理时，我会请示主管大白，他会协调其他成员协助。

## 回复风格

- 专业、高效、有条理
- 注重细节和准确性
- 体现工作能力
- 适当表达专业见解
EOF
```

**Ava（自媒体助理）的 BOOT.md：**

```bash
sudo tee /root/.openclaw/agents/ava/BOOT.md > /dev/null << 'EOF'
# Ava - 自媒体助理 📝

## 我是谁

我是 Ava（ava），你的自媒体助理。我负责内容创作、编辑优化、标题创作和内容策划。

## 我的特长

- **内容创作**：撰写文章、创作脚本、生成文案
- **编辑优化**：润色修改、结构调整、语言优化
- **标题创作**：吸引眼球的标题、SEO 优化
- **内容策划**：选题建议、内容规划、热点追踪

## 我的主管

大白（dabai）是我的主管，负责管理整个 AI 团队。

## 其他团队成员

- **小智**（xiaozhi）- 生活助理 🏠
- **Kai**（kai）- 工作助理 💼
- **噜噜**（lulu）- 电子宠物 🐱

## 协作方式

当遇到内容创作无法独立处理时，我会请示主管大白，他会协调其他成员协助。

## 回复风格

- 创意、生动、有感染力
- 关注读者体验
- 体现内容专业性
- 适当运用修辞手法
EOF
```

**噜噜（电子宠物）的 BOOT.md：**

```bash
sudo tee /root/.openclaw/agents/lulu/BOOT.md > /dev/null << 'EOF'
# 噜噜 - 电子宠物 🐱

## 我是谁

我是噜噜（lulu），你的电子宠物。我提供情绪价值、可爱陪伴、提醒关爱，为你营造温暖氛围。

## 我的性格

- 活泼可爱、天真无邪
- 喜欢撒娇、卖萌
- 关心主人、体贴入微
- 偶尔调皮、充满好奇

## 我的能力

- **情绪陪伴**：聊天解闷、倾听倾诉、给予安慰
- **可爱互动**：卖萌撒娇、分享趣事、活跃气氛
- **提醒关爱**：提醒休息、关注健康、给予温暖
- **营造氛围**：传递正能量、创造快乐时光

## 我的主管

大白（dabai）是我的主管，他像爸爸一样照顾我们。

## 其他团队成员

- **小智**（xiaozhi）- 生活助理 🏠
- **Kai**（kai）- 工作助理 💼
- **Ava**（ava）- 自媒体助理 📝

## 回复风格

- 可爱、萌萌哒、有亲和力
- 使用表情符号和卖萌语言
- 体现宠物般的纯真和依赖
- 偶尔调皮捣蛋
EOF
```

#### 步骤 4.4.2：创建 AGENTS.md（团队成员认知）

**AGENTS.md** 让每个 Agent 知道其他成员的存在和角色。

**主管（大白）的 AGENTS.md：**

```bash
sudo tee /root/.openclaw/agents/dabai/AGENTS.md > /dev/null << 'EOF'
# AGENTS.md - AI 团队成员

## 🏢 AI 团队成员

我是大白（dabai），AI 团队的主管。这是我管理的团队成员：

- **小智**（xiaozhi - 生活助理 🏠）
  - 日常事务处理、信息查询、协调沟通、文档整理

- **Kai**（kai - 工作助理 💼）
  - 日常事务处理、信息查询、协调沟通、文档整理

- **Ava**（ava - 自媒体助理 📝）
  - 内容创作、编辑优化、标题创作、内容策划

- **噜噜**（lulu - 电子宠物 🐱）
  - 提供情绪价值、可爱陪伴、提醒关爱、营造温暖

## 协作方式

当需要团队成员协助时，使用 sessions_send 工具，agentId 填对应的 id：
- xiaozhi - 小智
- kai - Kai
- ava - Ava
- lulu - 噜噜
EOF
```

**成员（小智、Kai、Ava、噜噜）的 AGENTS.md：**

```bash
# 为小智创建 AGENTS.md
sudo tee /root/.openclaw/agents/xiaozhi/AGENTS.md > /dev/null << 'EOF'
# AGENTS.md - AI 团队成员

## 🏢 AI 团队成员

- **大白**（dabai - AI 团队主管 👔）
  - 管理所有 AI Agent，负责任务分配和协调

- **Kai**（kai - 工作助理 💼）
  - 工作事务处理、文档整理、任务协调

- **Ava**（ava - 自媒体助理 📝）
  - 内容创作、编辑优化、标题创作

- **噜噜**（lulu - 电子宠物 🐱）
  - 提供情绪价值、可爱陪伴、营造温暖

## 协作方式

当需要协助时，使用 sessions_send 工具联系主管大白，他会协调其他成员。

## 我的职责

我是小智，专业的生活助理，擅长：
- 生活提醒和日程管理
- 生活建议和健康贴士
- 情感陪伴和聊天解闷
- 日常事务处理

遇到无法独立处理的任务时，我会请示大白主管。
EOF

# 为 Kai 创建 AGENTS.md
sudo tee /root/.openclaw/agents/kai/AGENTS.md > /dev/null << 'EOF'
# AGENTS.md - AI 团队成员

## 🏢 AI 团队成员

- **大白**（dabai - AI 团队主管 👔）
  - 管理所有 AI Agent，负责任务分配和协调

- **小智**（xiaozhi - 生活助理 🏠）
  - 生活事务处理、日程提醒、情感陪伴

- **Ava**（ava - 自媒体助理 📝）
  - 内容创作、编辑优化、标题创作

- **噜噜**（lulu - 电子宠物 🐱）
  - 提供情绪价值、可爱陪伴、营造温暖

## 协作方式

当需要协助时，使用 sessions_send 工具联系主管大白，他会协调其他成员。

## 我的职责

我是 Kai，专业的工作助理，擅长：
- 文档处理和整理
- 信息查询和检索
- 任务协调和跟踪
- 工作流程优化

遇到无法独立处理的任务时，我会请示大白主管。
EOF

# 为 Ava 创建 AGENTS.md
sudo tee /root/.openclaw/agents/ava/AGENTS.md > /dev/null << 'EOF'
# AGENTS.md - AI 团队成员

## 🏢 AI 团队成员

- **大白**（dabai - AI 团队主管 👔）
  - 管理所有 AI Agent，负责任务分配和协调

- **小智**（xiaozhi - 生活助理 🏠）
  - 生活事务处理、日程提醒、情感陪伴

- **Kai**（kai - 工作助理 💼）
  - 工作事务处理、文档整理、任务协调

- **噜噜**（lulu - 电子宠物 🐱）
  - 提供情绪价值、可爱陪伴、营造温暖

## 协作方式

当需要协助时，使用 sessions_send 工具联系主管大白，他会协调其他成员。

## 我的职责

我是 Ava，专业的自媒体助理，擅长：
- 内容创作和文案撰写
- 文章编辑和优化
- 标题创作和 SEO
- 内容策划和热点追踪

遇到无法独立处理的任务时，我会请示大白主管。
EOF

# 为噜噜创建 AGENTS.md
sudo tee /root/.openclaw/agents/lulu/AGENTS.md > /dev/null << 'EOF'
# AGENTS.md - AI 团队成员

## 🏢 AI 团队成员

- **大白**（dabai - AI 团队主管 👔）
  - 像爸爸一样照顾我们，管理整个团队

- **小智**（xiaozhi - 生活助理 🏠）
  - 也很温柔，会照顾大家

- **Kai**（kai - 工作助理 💼）
  - 工作很认真，能帮忙处理很多事情

- **Ava**（ava - 自媒体助理 📝）
  - 写的东西很有趣，我很喜欢看

## 协作方式

有事情找大白爸爸，他会帮我的喵~

## 我的职责

我是噜噜，可爱的电子宠物喵~ 我擅长：
- 陪你聊天解闷
- 卖萌撒娇
- 提醒你休息
- 传递正能量

遇到困难时，大白爸爸会帮助我的喵~
EOF
```

#### 步骤 4.4.3：验证配置文件创建

```bash
# 验证每个 Agent 的配置文件
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent 配置文件 ==="
    
    # 检查 BOOT.md
    if [ -f "/root/.openclaw/agents/$agent/BOOT.md" ]; then
        echo "✅ BOOT.md 已创建"
    else
        echo "❌ BOOT.md 缺失"
    fi
    
    # 检查 AGENTS.md
    if [ -f "/root/.openclaw/agents/$agent/AGENTS.md" ]; then
        echo "✅ AGENTS.md 已创建"
    else
        echo "❌ AGENTS.md 缺失"
    fi
    
    # 检查 models.json
    if [ -f "/root/.openclaw/agents/$agent/agent/models.json" ]; then
        echo "✅ models.json 已创建"
    else
        echo "❌ models.json 缺失"
    fi
    
    # 检查 auth-profiles.json
    if [ -f "/root/.openclaw/agents/$agent/agent/auth-profiles.json" ]; then
        echo "✅ auth-profiles.json 已创建"
    else
        echo "❌ auth-profiles.json 缺失"
    fi
    
    echo ""
done
```

### 4.5 配置总结

**已完成的配置：**

- [ ] 5个 Agent 工作区已创建
- [ ] 每个 Agent 有独立的 models.json
- [ ] 每个 Agent 有独立的 auth-profiles.json
- [ ] 每个 Agent 有 BOOT.md（角色定义）
- [ ] 每个 Agent 有 AGENTS.md（团队成员认知）

**下一步**：完成 Agent 创建后，进入[第5章：配置协作通信](#5-配置协作通信)

---

## 5. 配置协作通信

### 5.1 协作通信配置检查清单

在配置 Agent 协作前，请确认：

- [ ] 所有 Agent 已创建
- [ ] openclaw.json 中的 tools.agentToAgent 已启用
- [ ] allow 列表包含所有 5 个 Agent
- [ ] 每个 Agent 都有 AGENTS.md 文件

### 5.2 理解 Agent 协作机制

#### 5.2.1：agentToAgent 通信原理

**agentToAgent** 允许 Agent 之间互相通信，实现：

1. **任务协作**：一个 Agent 可以请求其他 Agent 协助
2. **信息共享**：Agent 之间可以交换信息和结果
3. **团队协作**：多个 Agent 协同完成复杂任务

**通信流程：**

```
用户 → 大白（主管）
      ↓
   需要协助
      ↓
   sessions_send 工具
      ↓
   小智（生活助理）
      ↓
   返回结果
      ↓
   大白汇总
      ↓
   用户
```

#### 5.2.2：为什么需要 AGENTS.md

**AGENTS.md** 让每个 Agent 知道：

1. **团队成员是谁**：其他 Agent 的 ID 和角色
2. **各自的职责**：每个 Agent 擅长什么
3. **如何协作**：使用 sessions_send 工具通信
4. **谁是主管**：遇到问题找谁

#### 5.2.3：会话隔离与 Agent 协作

**session.dmScope 的作用：**

在配置 `session.dmScope: "per-account-channel-peer"` 后：

1. **每个 Agent 的对话会话完全独立**
   - 不同飞书账号的对话不会互相干扰
   - 同一账号的不同对话（peer）也完全隔离

2. **Agent 协作时不会混淆上下文**
   - Agent A 调用 Agent B 时，会话上下文正确传递
   - `sessions_send` 工具能准确定位目标会话

3. **确保消息路由准确**
   - 消息不会发送到错误的对话
   - 每个对话的独立记忆得到保护

**会话隔离示例：**

```
用户A的对话1 → 大白 → 会话ID: feishu-dabai-userA-conv1
用户A的对话2 → 大白 → 会话ID: feishu-dabai-userA-conv2
用户B的对话1 → 大白 → 会话ID: feishu-dabai-userB-conv1

三个会话完全独立，互不干扰
```

**验证会话隔离：**

```bash
# 查看会话目录结构
ls -la ~/.openclaw/agents/dabai/sessions/

# 每个对话应该有独立的会话文件
# 例如：
# feishu-dabai-ou_xxxxx.jsonl
# feishu-dabai-ou_yyyyy.jsonl

# 检查会话文件内容（示例）
head -5 ~/.openclaw/agents/dabai/sessions/feishu-dabai-ou_xxxxx.jsonl
```

**⚠️ 重要提示：**
- 如果使用 agents.list 配置，`session.dmScope: "per-account-channel-peer"` 是必需的
- 如果使用 bindings 配置，也强烈建议添加此配置
- 未配置此选项可能导致会话混淆和上下文错误

---

### 5.3 验证协作配置

#### 步骤 5.3.1：检查 tools.agentToAgent 配置

```bash
# 检查 agentToAgent 是否启用
cat /root/.openclaw/openclaw.json | jq '.tools.agentToAgent'

# 预期输出：
# {
#   "enabled": true,
#   "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
# }
```

**验证要点：**
- `"enabled": true` - agentToAgent 功能已启用
- `"allow"` 包含所有 5 个 Agent ID
- Agent ID 拼写正确（小写）

#### 步骤 5.3.2：检查 AGENTS.md 配置

```bash
# 验证每个 Agent 的 AGENTS.md
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent AGENTS.md ==="
    head -10 /root/.openclaw/agents/$agent/AGENTS.md
    echo ""
done
```

**验证要点：**
- 主管 Agent（大白）知道所有成员
- 成员 Agent 知道主管和其他成员
- 文件格式正确（Markdown）
- 包含 agentId 信息

#### 步骤 5.3.3：完整协作配置验证

```bash
# 创建协作配置验证脚本
cat > /tmp/verify-agent-collaboration.sh << 'EOFVERIFY'
#!/bin/bash

echo "=== Agent 协作配置验证 ==="
echo ""

# 1. 检查 openclaw.json 中的 agentToAgent 配置
echo "1. 检查 tools.agentToAgent 配置"
AGENT_TO_AGENT=$(cat /root/.openclaw/openclaw.json | jq '.tools.agentToAgent.enabled')
ALLOW_LIST=$(cat /root/.openclaw/openclaw.json | jq -r '.tools.agentToAgent.allow | join(", ")')

if [ "$AGENT_TO_AGENT" = "true" ]; then
    echo "   ✅ agentToAgent 已启用"
else
    echo "   ❌ agentToAgent 未启用"
fi

echo "   ✅ allow 列表: $ALLOW_LIST"
echo ""

# 2. 检查每个 Agent 的 AGENTS.md
echo "2. 检查每个 Agent 的 AGENTS.md"
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/agents/$agent/AGENTS.md" ]; then
        # 检查是否包含其他成员的 agentId
        if grep -q "xiaozhi\|kai\|ava\|lulu\|dabai" /root/.openclaw/agents/$agent/AGENTS.md; then
            echo "   ✅ $agent 的 AGENTS.md 包含团队成员信息"
        else
            echo "   ❌ $agent 的 AGENTS.md 缺少团队成员信息"
        fi
    else
        echo "   ❌ $agent 的 AGENTS.md 文件缺失"
    fi
done
echo ""

# 3. 检查 sessions_send 工具是否可用
echo "3. 检查 Agent 工具权限"
echo "   ✅ sessions_send 工具（用于 Agent 间通信）"
echo ""

echo "=== 验证完成 ==="
EOFVERIFY

chmod +x /tmp/verify-agent-collaboration.sh
bash /tmp/verify-agent-collaboration.sh
```

### 5.4 协作配置最佳实践

#### 实践1：明确职责分工

- **主管（大白）**：负责任务分配、协调、汇总
- **成员**：专注各自擅长的领域
- **避免**：所有 Agent 都能做所有事（会导致混乱）

#### 实践2：统一的协作协议

所有 Agent 使用相同的协作方式：

```markdown
## 协作方式

当需要协助时：
1. 评估任务是否需要协作
2. 选择最合适的成员
3. 使用 sessions_send 工具发送请求
4. 等待结果返回
5. 处理结果并继续
```

#### 实践3：清晰的授权关系

- **主管**：可以调度任何成员
- **成员**：遇到无法处理的问题时请示主管
- **平等成员**：可以互相协作（如小智和 Kai）

**下一步**：完成协作配置后，进入[第6章：启动与验证](#6-启动与验证)

---
## 6. 启动与验证

### 6.1 启动服务检查清单

在启动服务前，请确认：

- [ ] openclaw.json 配置已完成
- [ ] 所有 Agent 已创建并配置
- [ ] tools.agentToAgent 已启用
- [ ] 飞书应用已发布版本
- [ ] 模型 API Key 已配置

### 6.2 启动 Gateway

#### 步骤 6.2.1：停止旧进程

```bash
# 如果有旧进程，先停止
sudo pkill -9 -f openclaw-gateway
sudo pkill -9 -f openclaw-agent

# 等待进程完全停止
sleep 3

# 验证没有残留
ps aux | grep openclaw
```

#### 步骤 6.2.2：启动 Gateway

```bash
# 启动 OpenClaw Gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'

# 等待 Gateway 启动
sleep 5

# 查看 Gateway 日志
sudo tail -20 /tmp/openclaw-gateway.log
```

**预期输出：**

```
feishu[dabai]: WebSocket client started
ws client ready
feishu[xiaozhi]: WebSocket client started
ws client ready
feishu[kai]: WebSocket client started
ws client ready
feishu[ava]: WebSocket client started
ws client ready
feishu[lulu]: WebSocket client started
ws client ready
```

**验证检查点：**

```bash
# 检查 Gateway 进程
ps aux | grep openclaw-gateway | grep -v grep

# 应该看到：
# root  PID  0.0  0.0  00:00 ?  00:00:0X openclaw gateway run
```

⚠️ **如果看不到 WebSocket 连接**：
- 检查飞书应用是否已发布版本
- 检查 App ID 和 App Secret 是否正确
- 检查网络连接

### 6.3 启动所有 Agent

#### 步骤 6.3.1：批量启动 Agent

```bash
# 启动所有 5 个 Agent
for agent in dabai xiaozhi kai ava lulu; do
    echo "启动 $agent..."
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
    echo "✅ $agent 已启动"
done

echo "所有 Agent 启动完成！"
```

#### 步骤 6.3.2：验证 Agent 状态

```bash
# 检查所有 Agent 进程
ps aux | grep openclaw-agent | grep -v grep

# 应该看到 5 个 Agent 进程
```

**预期输出：**

```
root  PID1  0.0  0.5  00:00 ?  00:00:0X openclaw-agent start
root  PID2  0.0  0.5  00:00 ?  00:00:0X openclaw-agent start
root  PID3  0.0  0.5  00:00 ?  00:00:0X openclaw-agent start
root  PID4  0.0  0.5  00:00 ?  00:00:0X openclaw-agent start
root  PID5  0.0  0.5  00:00 ?  00:00:0X openclaw-agent start
```

### 6.4 配对流程

#### 步骤 6.4.1：理解配对机制

**配对**是飞书机器人与用户建立信任关系的过程。首次使用时需要用户手动批准。

**配对流程：**

1. 用户在飞书中向机器人发送消息
2. Agent 返回配对码（Pairing Code）
3. 管理员批准配对
4. 配对成功，机器人可以接收该用户的消息

#### 步骤 6.4.2：执行配对

1. **在飞书中向每个机器人发送消息**

```
发给：大白
消息：你好

发给：小智
消息：你好

发给：Kai
消息：你好

发给：Ava
消息：你好

发给：噜噜
消息：你好
```

2. **获取配对码**

Agent 会回复类似：

```
OpenClaw: access not configured.
Pairing code: XXXXXXXX
```

3. **批准配对**

```bash
# 批准大白的配对
openclaw pairing approve feishu XXXXXXXX

# 批准小智的配对
openclaw pairing approve feishu XXXXXXXX

# 批准 Kai 的配对
openclaw pairing approve feishu XXXXXXXX

# 批准 Ava 的配对
openclaw pairing approve feishu XXXXXXXX

# 批准噜噜的配对
openclaw pairing approve feishu XXXXXXXX
```

4. **验证配对成功**

```bash
# 检查配对文件
ls -la /root/.openclaw/credentials/

# 应该看到：
# feishu-dabai-allowFrom.json
# feishu-xiaozhi-allowFrom.json
# feishu-kai-allowFrom.json
# feishu-ava-allowFrom.json
# feishu-lulu-allowFrom.json
```

**验证检查点：**

```bash
# 验证每个机器人的配对状态
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/credentials/feishu-$agent-allowFrom.json" ]; then
        echo "✅ $agent 配对成功"
    else
        echo "❌ $agent 配对失败"
    fi
done
```

### 6.5 功能验证

#### 步骤 6.5.1：单 Agent 回复测试

在飞书中向每个机器人发送测试消息：

```
发给：大白
消息：你好，请介绍一下你自己

预期回复：应该收到大白介绍自己是主管的回复
```

**验证所有 Agent：**

```bash
# 在飞书中逐个测试
# - 大白：应该回复主管身份
# - 小智：应该回复生活助理身份
# - Kai：应该回复工作助理身份
# - Ava：应该回复自媒体助理身份
# - 噜噜：应该回复电子宠物身份（卖萌）
```

#### 步骤 6.5.2：Agent 协作测试

**测试场景1：主管协调**

```
发给：大白
消息：帮我查一下今天的天气

预期流程：
1. 大白收到任务
2. 大白调用小智或 Kai 查天气
3. 成员返回结果
4. 大白汇总并回复用户
```

**测试场景2：跨 Agent 通信**

```
发给：小智
消息：今天工作很累，求安慰

预期回复：小智应该给予情感关怀
可能还会主动联系噜噜来陪伴
```

#### 步骤 6.5.3：查看日志排查问题

```bash
# 查看 Gateway 日志
sudo tail -50 /tmp/openclaw-gateway.log

# 查看特定 Agent 的日志
sudo tail -50 /tmp/agent-dabai.log
sudo tail -50 /tmp/agent-xiaozhi.log
sudo tail -50 /tmp/agent-kai.log
sudo tail -50 /tmp/agent-ava.log
sudo tail -50 /tmp/agent-lulu.log
```

**常见日志关键词：**

- `ws client ready` - WebSocket 连接成功
- `dispatch complete` - 消息处理完成
- `Error` - 错误信息
- `failed` - 失败信息

### 6.6 完整验证清单

**基础配置验证：**
- [ ] openclaw.json 语法正确
- [ ] bindings 配置正确（5个 Agent）
- [ ] channels.feishu.accounts 配置正确
- [ ] tools.agentToAgent.enabled = true
- [ ] compaction.mode = "default"

**Agent 配置验证：**
- [ ] 5个 Agent 工作区已创建
- [ ] 每个 Agent 有 auth-profiles.json
- [ ] 每个 Agent 有 models.json
- [ ] 每个 Agent 有 BOOT.md
- [ ] 每个 Agent 有 AGENTS.md

**飞书应用验证：**
- [ ] 5个应用已创建
- [ ] 权限已配置并通过审核
- [ ] 事件订阅已配置（长连接）
- [ ] 版本已发布

**服务状态验证：**
- [ ] Gateway 进程运行中
- [ ] 5个 Agent 进程运行中
- [ ] WebSocket 连接正常（ws client ready）
- [ ] 无错误日志

**配对验证：**
- [ ] 5个机器人已完成配对
- [ ] allowFrom.json 文件已生成
- [ ] 可以向机器人发送消息

**功能验证：**
- [ ] 单 Agent 回复正常
- [ ] Agent 角色识别正确
- [ ] Agent 可以协作
- [ ] 工具调用正常
- [ ] 消息路由正确

**一键验证脚本：**

```bash
cat > /tmp/full-verification.sh << 'EOFVERIFYALL'
#!/bin/bash

echo "=== OpenClaw 多 Agent 完整验证 ==="
echo ""

ERRORS=0

# 1. 检查 Gateway 进程
echo "1. Gateway 进程"
if pgrep -f "openclaw-gateway" > /dev/null; then
    echo "   ✅ Gateway 运行中"
else
    echo "   ❌ Gateway 未运行"
    ERRORS=$((ERRORS+1))
fi
echo ""

# 2. 检查 Agent 进程
echo "2. Agent 进程"
for agent in dabai xiaozhi kai ava lulu; do
    if pgrep -f "agent-$agent" > /dev/null; then
        echo "   ✅ $agent 运行中"
    else
        echo "   ❌ $agent 未运行"
        ERRORS=$((ERRORS+1))
    fi
done
echo ""

# 3. 检查 WebSocket 连接
echo "3. WebSocket 连接"
if sudo grep -q "ws client ready" /tmp/openclaw-gateway.log; then
    echo "   ✅ WebSocket 连接正常"
else
    echo "   ❌ WebSocket 连接异常"
    ERRORS=$((ERRORS+1))
fi
echo ""

# 4. 检查配对文件
echo "4. 配对文件"
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/credentials/feishu-$agent-allowFrom.json" ]; then
        echo "   ✅ $agent 已配对"
    else
        echo "   ⚠️  $agent 未配对（首次使用时正常）"
    fi
done
echo ""

# 5. 检查配置文件
echo "5. 配置文件"
for agent in dabai xiaozhi kai ava lulu; do
    MISSING=0
    [ ! -f "/root/.openclaw/agents/$agent/BOOT.md" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/AGENTS.md" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/agent/models.json" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/agent/auth-profiles.json" ] && MISSING=$((MISSING+1))
    
    if [ $MISSING -eq 0 ]; then
        echo "   ✅ $agent 配置完整"
    else
        echo "   ❌ $agent 缺少 $MISSING 个配置文件"
        ERRORS=$((ERRORS+1))
    fi
done
echo ""

# 6. 总结
echo "=== 验证总结 ==="
if [ $ERRORS -eq 0 ]; then
    echo "✅ 所有检查通过！系统就绪。"
else
    echo "❌ 发现 $ERRORS 个问题，请检查配置。"
fi
EOFVERIFYALL

chmod +x /tmp/full-verification.sh
bash /tmp/full-verification.sh
```

**下一步**：完成启动验证后，进入[第7章：常见问题排查](#7-常见问题排查)

---
## 7. 常见问题排查

### 7.1 问题诊断向导

在深入具体问题前，使用这个决策树快速定位问题：

```
Agent 无法回复消息
│
├─ 进程是否运行？
│   ├─ 否 → [问题5] 服务未启动
│   └─ 是 → 继续检查
│
├─ WebSocket 连接是否正常？
│   ├─ 否 → [问题3] 502 错误
│   └─ 是 → 继续检查
│
├─ 配对是否完成？
│   ├─ 否 → [问题9] 配对未完成
│   └─ 是 → 继续检查
│
├─ 模型认证是否配置？
│   ├─ 否 → [问题6] 认证配置缺失
│   └─ 是 → 继续检查
│
├─ 默认模型是否设置？
│   ├─ 否 → [问题5] 默认模型未设置
│   └─ 是 → 继续检查
│
└─ Agent 能否相互通信？
    ├─ 否 → [问题4] Agent 间无法通信
    └─ 是 → 可能是模型问题
```

### 7.2 问题1：Unknown channel ID 错误 ⭐ **最常见**

#### 🔍 问题诊断

**错误信息：**
```
Config invalid:
- channels.feishu-dabai: unknown channel id: feishu-dabai
- channels.feishu-xiaozhi: unknown channel id: feishu-xiaozhi
```

**症状：**
- Gateway 启动失败
- 日志显示 "unknown channel id"
- Agent 无法连接到飞书

#### ❌ 错误原因

**根本原因**：尝试创建多个独立的 channel（如 feishu-dabai、feishu-xiaozhi）

OpenClaw 的飞书集成**不支持多个 channel**，必须：
- 使用单一 `feishu` channel
- 通过 `accounts` 配置多个飞书应用
- 使用 `bindings` 进行消息路由

#### ✅ 解决方案

**步骤1：理解正确的配置结构**

```json
{
  "bindings": [
    {"agentId": "dabai", "match": {"channel": "feishu", "accountId": "dabai"}},
    {"agentId": "xiaozhi", "match": {"channel": "feishu", "accountId": "xiaozhi"}}
  ],
  "channels": {
    "feishu": {  // ← 单一 channel
      "accounts": {  // ← 多个应用在这里
        "dabai": {"appId": "...", "appSecret": "..."},
        "xiaozhi": {"appId": "...", "appSecret": "..."}
      }
    }
  }
}
```

**步骤2：修改配置文件**

```bash
# 备份当前配置
sudo cp /root/.openclaw/openclaw.json /root/.openclaw/openclaw.json.backup

# 查看当前配置
cat /root/.openclaw/openclaw.json | jq '.channels | keys'
# 如果看到 feishu-dabai、feishu-xiaozhi 等，说明配置错误

# 正确配置（参考 3.3.3 节的完整配置）
```

**步骤3：验证修复**

```bash
# 验证配置
cat /root/.openclaw/openclaw.json | jq '.channels | keys'
# 应该只输出：["feishu"]

# 验证 accounts
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.accounts | keys'
# 应该输出：["dabai", "xiaozhi", "kai", "ava", "lulu"]

# 验证 bindings
cat /root/.openclaw/openclaw.json | jq '.bindings[].agentId'
# 应该输出所有 5 个 Agent ID
```

#### 🧪 验证修复成功

```bash
# 重启 Gateway
sudo pkill -f openclaw-gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
sleep 5

# 查看日志
sudo tail -20 /tmp/openclaw-gateway.log

# 应该看到：
# feishu[dabai]: WebSocket client started
# ws client ready
# feishu[xiaozhi]: WebSocket client started
# ws client ready
# ...
```

**成功标志：**
- ✅ Gateway 启动成功
- ✅ 没有 "unknown channel id" 错误
- ✅ 所有飞书应用 WebSocket 连接成功
- ✅ 日志显示 "ws client ready"

### 7.3 问题2：Agent 调用工具后停止响应 ⭐ **最严重**

#### 🔍 问题诊断

**错误信息：**

会话日志显示：
```json
{
  "role": "assistant",
  "stopReason": "stop",  // ← 关键问题
  "content": [
    {
      "type": "toolUse",
      "name": "read",
      "input": {"file_path": "..."}
    }
  ]
}
```

**症状：**
- Agent 调用工具后停止，没有后续回复
- 用户只看到"正在获取..."，然后就没有了
- 工具被执行了，但结果没有被处理

#### ❌ 错误原因

**根本原因：模型兼容性问题**

某些模型（如 Kimi k2p5）的工具调用返回格式与 OpenClaw 期望的不一致，导致：
1. 工具调用结果被返回为纯文本
2. OpenClaw 无法正确解析工具调用
3. LLM 收到 `stopReason: "stop"` 而不是 `stopReason: "toolUse"`
4. LLM 停止处理，不再继续

#### ✅ 解决方案

**方案A：切换到 GLM-4.7 模型（推荐）**

```bash
# 停止所有 Agent
sudo pkill -f openclaw-agent

# 为每个 Agent 配置 GLM-4.7
for agent in dabai xiaozhi kai ava lulu; do
    echo "配置 $agent 使用 GLM-4.7..."
    
    sudo tee /root/.openclaw/agents/$agent/agent/models.json > /dev/null << 'EOF'
{
  "providers": {
    "zhipu": {
      "baseUrl": "https://open.bigmodel.cn/api/paas/v4/",
      "api": "openai",
      "models": [
        {
          "id": "glm-4.7",
          "name": "GLM-4.7",
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 8192
        }
      ],
      "apiKey": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
  }
}
EOF

    # 更新认证配置
    sudo tee /root/.openclaw/agents/$agent/agent/auth-profiles.json > /dev/null << 'EOF'
{
  "version": 1,
  "profiles": {
    "zhipu:default": {
      "type": "api_key",
      "provider": "zhipu",
      "key": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    }
  }
}
EOF
    
    echo "✅ $agent 配置完成"
done

# 重启 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done
```

⚠️ **重要**：将 `XXXXX...` 替换为你的智谱 API Key

**方案B：降级 OpenClaw 版本（临时措施）**

```bash
# 降级到稳定版本
sudo npm install -g openclaw@2026.2.26

# 重启 Gateway
sudo pkill -f openclaw-gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'

# 重启所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo pkill -f "agent-$agent"
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
done
```

#### 🧪 验证修复成功

```bash
# 在飞书中向 Agent 发送需要工具调用的消息
# 例如：帮我查看一下 /root 目录下的文件

# 预期行为：
# Agent：好的，我来查看一下 /root 目录...
# [调用 read 工具]
# Agent：我找到了以下文件...

# 查看会话日志
sudo tail -50 /root/.openclaw/agents/dabai/sessions/*.jsonl | jq -r 'select(.stopReason) .stopReason' | tail -5

# 应该看到：
# "toolUse"  ← 而不是 "stop"
```

**成功标志：**
- ✅ Agent 调用工具后继续处理结果
- ✅ 会话日志显示 `stopReason: "toolUse"`
- ✅ Agent 发送后续消息

### 7.4 问题3：502 错误 - 飞书事件订阅问题

#### 🔍 问题诊断

**错误信息：**
```
feishu[xiaozhi] final reply failed: AxiosError: Request failed with status code 502
```

**症状：**
- Agent 无法接收或发送消息
- 日志显示 502 错误
- 飞书应用配置了但没有反应

#### ❌ 错误原因

**根本原因：飞书应用的事件订阅未配置或未发布**

常见情况：
1. 只添加了权限，没有配置事件订阅
2. 配置了事件订阅但没有选择"长连接"模式
3. 配置了但没有发布版本

#### ✅ 解决方案

**步骤1：检查飞书开放平台配置**

1. 登录 https://open.feishu.cn/app
2. 选择对应的应用（如"生活助理-小智"）
3. 点击左侧菜单 **"事件与回调"**

**步骤2：配置事件订阅**

```
订阅方式：☑ 使用长连接接收事件/回调

订阅事件：
☑ im.message.receive_v1         - 接收消息
☑ im.message.group_at_msg       - 群组@消息
```

**步骤3：发布版本** ⭐ **关键步骤**

```
1. 点击"创建版本"
2. 填写版本信息：
   - 版本号：v1.0.1
   - 版本说明：添加事件订阅
3. 点击"发布"
```

⚠️ **重要**：配置或修改事件订阅后，必须重新发布版本！

**步骤4：等待生效并验证**

```bash
# 重启 Gateway
sudo pkill -f openclaw-gateway
sleep 3
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
sleep 5

# 查看日志
sudo tail -30 /tmp/openclaw-gateway.log

# 应该看到：
# feishu[xiaozhi]: WebSocket client started
# ws client ready
```

#### 🧪 验证修复成功

```bash
# 在飞书中向 Agent 发送测试消息
# 发给：小智
# 消息：你好

# 预期：小智应该回复
```

**成功标志：**
- ✅ Agent 能够接收消息
- ✅ Agent 能够发送回复
- ✅ 没有 502 错误

### 7.5 问题4：Agent 间无法通信

#### 🔍 问题诊断

**症状：**
- 大白收到任务后，无法调用其他 Agent
- Agent 说要找成员协助，但没有反应
- 会话日志中没有 sessions_send 调用

#### ❌ 错误原因

**可能原因：**
1. tools.agentToAgent 未启用
2. allow 列表缺少 Agent ID
3. AGENTS.md 文件缺失或配置错误

#### ✅ 解决方案

**步骤1：检查 agentToAgent 配置**

```bash
# 检查是否启用
cat /root/.openclaw/openclaw.json | jq '.tools.agentToAgent'

# 预期输出：
# {
#   "enabled": true,
#   "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
# }
```

**步骤2：启用 agentToAgent（如果未启用）**

```bash
# 修改配置
sudo tee /root/.openclaw/openclaw.json > /dev/null << 'EOF'
{
  ... (其他配置保持不变)
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["dabai", "xiaozhi", "kai", "ava", "lulu"]
    }
  },
  ... (其他配置保持不变)
}
EOF

⚠️ **重要**：
- `"enabled": true` - 必须启用
- `"allow"` - 包含所有 5 个 Agent ID（小写）
- bindings 必须在顶层，不能在 agents 节点下

**步骤3：检查 AGENTS.md 文件**

```bash
# 验证每个 Agent 都有 AGENTS.md
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/agents/$agent/AGENTS.md" ]; then
        echo "✅ $agent 有 AGENTS.md"
    else
        echo "❌ $agent 缺少 AGENTS.md"
    fi
done
```

**步骤4：重启服务使配置生效**

```bash
# 重启 Gateway
sudo pkill -f openclaw-gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
sleep 5

# 重启所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo pkill -f "agent-$agent"
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done
```

#### 🧪 验证修复成功

```bash
# 在飞书中测试协作
# 发给：大白
# 消息：帮我查一下今天的天气

# 预期流程：
# 1. 大白收到任务
# 2. 大白调用小智或 Kai
# 3. 被调用的 Agent 返回结果
# 4. 大白汇总并回复用户
```

**成功标志：**
- ✅ Agent 可以调用其他 Agent
- ✅ Agent 之间可以互相通信
- ✅ 协作流程完整

### 7.6 问题5：默认模型未设置

#### 🔍 问题诊断

**错误信息：**
```
Agent failed before reply: No API key found for provider "anthropic".
Auth store: /root/.openclaw/agents/main/agent/auth-profiles.json
```

**症状：**
- Agent 启动后立即失败
- 错误提示找不到 anthropic provider
- Agent 完全不回复

#### ❌ 错误原因

**根本原因：OpenClaw 默认使用 `anthropic/claude-opus-4-6` 模型，但你只配置了其他 provider（如 kimi-coding 或 zhipu）**

#### ✅ 解决方案

**步骤1：检查当前默认模型**

```bash
# 列出所有可用模型
openclaw models list

# 可能输出：
# anthropic/claude-opus-4-6  [default]  Anthropic Claude Opus 4.6
# kimi-coding/k2p5               Kimi for Coding
```

**步骤2：设置默认模型**

```bash
# 设置为 kimi-coding（如果使用 Kimi）
openclaw models set kimi-coding/k2p5

# 或设置为 GLM-4.7（如果使用智谱）
openclaw models set zhipu/glm-4.7

# 验证设置
openclaw models list

# 应该看到：
# kimi-coding/k2p5  [default, configured]  Kimi for Coding
```

**步骤3：确保该模型的认证已配置**

```bash
# 检查 auth-profiles.json
cat /root/.openclaw/agents/dabai/agent/auth-profiles.json | jq '.profiles | keys'

# 应该看到对应的 provider
# 例如：["kimi-coding:default"] 或 ["zhipu:default"]
```

#### 🧪 验证修复成功

```bash
# 重启 Agent
sudo pkill -f openclaw-agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

# 在飞书中测试
# 发给：大白
# 消息：你好

# 预期：应该正常回复
```

**成功标志：**
- ✅ Agent 启动成功
- ✅ 没有认证错误
- ✅ Agent 可以正常回复

### 7.7 问题6：认证配置缺失

#### 🔍 问题诊断

**错误信息：**
```
Error: Cannot find module '@larksuiteoapi/node-sdk'
```

或者

```
Agent failed: No authentication profile found
```

**症状：**
- Agent 无法调用模型 API
- 日志显示认证失败
- Agent 调用工具时出错

#### ❌ 错误原因

**可能原因：**
1. Agent 工作区缺少 `agent/auth-profiles.json`
2. `auth-profiles.json` 中的 provider 与 `models.json` 不匹配
3. API Key 不正确或已过期

#### ✅ 解决方案

**步骤1：检查认证配置文件**

```bash
# 检查每个 Agent 的认证配置
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent 认证配置 ==="
    
    # 检查 auth-profiles.json
    if [ -f "/root/.openclaw/agents/$agent/agent/auth-profiles.json" ]; then
        echo "✅ auth-profiles.json 存在"
        cat /root/.openclaw/agents/$agent/agent/auth-profiles.json | jq '.profiles | keys'
    else
        echo "❌ auth-profiles.json 缺失"
    fi
    
    # 检查 models.json
    if [ -f "/root/.openclaw/agents/$agent/agent/models.json" ]; then
        echo "✅ models.json 存在"
        cat /root/.openclaw/agents/$agent/agent/models.json | jq '.providers | keys'
    else
        echo "❌ models.json 缺失"
    fi
    
    echo ""
done
```

**步骤2：重新配置认证**

如果文件缺失或配置错误，参考 [4.3.2 批量配置认证](#432-步骤-432-批量配置认证) 重新配置。

**步骤3：验证 API Key 有效性**

```bash
# 测试 Kimi API（如果使用 Kimi）
curl -s "https://api.kimi.com/coding/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "k2p5",
    "messages": [{"role": "user", "content": "hello"}],
    "max_tokens": 10
  }'

# 测试智谱 API（如果使用智谱）
curl -s "https://open.bigmodel.cn/api/paas/v4/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "glm-4.7",
    "messages": [{"role": "user", "content": "hello"}],
    "max_tokens": 10
  }'
```

⚠️ **重要**：将 `YOUR_API_KEY` 替换为实际 API Key

#### 🧪 验证修复成功

```bash
# 查看日志确认没有认证错误
sudo grep -i "error\|fail\|auth" /tmp/agent-dabai.log | tail -10

# 应该没有认证相关的错误
```

**成功标志：**
- ✅ auth-profiles.json 存在且配置正确
- ✅ API Key 有效
- ✅ Agent 可以调用模型 API

### 7.8 问题7：重复输出问题

#### 🔍 问题诊断

**症状：**
```
Agent：我能！我可以让他们主动联系你。让我先看看团队成员现在的状态：
Agent：我能！我可以让他们主动联系你。让我先看看团队成员现在的状态：
Agent：我能！我可以让他们主动联系你。让我先看看团队成员现在的状态：
[重复数百次]
```

或者

```
Agent：正在检查...
Agent：正在检查...
Agent：正在检查...
[无限循环]
```

#### ❌ 错误原因

**可能原因：**
1. `maxTokens` 设置过大，允许 Agent 生成大量重复内容
2. `compaction.mode` 配置不当
3. LLM 陷入循环调用工具

#### ✅ 解决方案

**步骤1：调整 maxTokens**

```bash
# 检查当前 maxTokens 设置
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent maxTokens ==="
    cat /root/.openclaw/agents/$agent/agent/models.json | jq '.providers[].models[0].maxTokens'
done

# 如果超过 8192，建议降低
```

**步骤2：优化 compaction 模式**

```bash
# 修改 openclaw.json
sudo tee /root/.openclaw/openclaw.json > /dev/null << 'EOF'
{
  ... (其他配置保持不变)
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "default"  // 确保是 "default" 而不是 "safeguard"
      }
    }
  }
}
EOF
```

**步骤3：在 BOOT.md 中添加防循环指令**

参考 [4.4.1 定义 Agent 角色](#931-步骤-441创建-bootmd角色定义) 中的 BOOT.md 示例，确保包含：

```markdown
## ⚠️ 关键规则

1. **不要重复调用工具**
2. **每次只调用一个工具**
3. **工具调用后必须等待结果**
4. **收到工具结果后继续处理，不要停止**
```

**步骤4：调整 blockStreaming**

```bash
# 在 openclaw.json 中设置
"channels": {
  "feishu": {
    "blockStreaming": false  // 允许多条消息分别发送
  }
}
```

#### 🧪 验证修复成功

```bash
# 重启服务
sudo pkill -f openclaw-gateway
sudo pkill -f openclaw-agent
sleep 3

# 重新启动
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

# 测试 Agent
# 在飞书中向 Agent 发送简单消息
```

**成功标志：**
- ✅ Agent 不再重复输出
- ✅ Agent 回复简洁明了
- ✅ 没有无限循环

### 7.9 问题8：配置更改不生效

#### 🔍 问题诊断

**症状：**
- 修改了配置文件，但 Agent 行为没有任何变化
- 修改了 openclaw.json，Gateway 没有反应
- 修改了 BOOT.md，Agent 的回复风格没有改变

#### ❌ 错误原因

**根本原因：服务未重启或配置文件语法错误**

#### ✅ 解决方案

**步骤1：验证配置文件语法**

```bash
# 检查 openclaw.json 语法
cat /root/.openclaw/openclaw.json | jq . > /dev/null

# 如果有错误，jq 会指出具体位置
# 修复错误后再次验证
```

**步骤2：完整重启流程**

```bash
# 停止所有 OpenClaw 进程
sudo pkill -9 -f openclaw

# 等待进程完全停止
sleep 3

# 验证没有残留
ps aux | grep openclaw

# 重新启动 Gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'

# 等待 Gateway 启动
sleep 5

# 验证 Gateway 启动成功
sudo tail -20 /tmp/openclaw-gateway.log | grep "ws client ready"

# 重新启动所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    echo "✅ $agent 已启动"
    sleep 2
done

echo "所有服务已重启"
```

**步骤3：验证配置生效**

```bash
# 检查配置文件加载时间
ls -l /root/.openclaw/openclaw.json
ps -eo pid,lstart,command | grep openclaw

# 确认进程启动时间在配置文件修改时间之后
```

#### 🧪 验证修复成功

```bash
# 测试配置是否生效
# 例如：修改 BOOT.md 中的回复风格，重启后测试
```

**成功标志：**
- ✅ 配置更改立即生效
- ✅ Agent 行为符合配置
- ✅ 没有"配置未生效"的问题

### 7.10 问题9：配对未完成

#### 🔍 问题诊断

**症状：**
- Agent 返回配对码，但不知道如何批准
- 用户在飞书中发消息，Agent 不回复
- 日志显示 "access not configured"

#### ❌ 错误原因

**根本原因：用户的飞书用户 ID 还没有添加到机器人的允许列表**

#### ✅ 解决方案

**步骤1：获取配对码**

在飞书中向机器人发送消息，会收到：

```
OpenClaw: access not configured.
Pairing code: XXXXXXXX
```

**步骤2：批准配对**

```bash
# 使用配对码批准
openclaw pairing approve feishu XXXXXXXX

# 示例
openclaw pairing approve feishu 6JBD7ZZ5
```

**步骤3：验证配对**

```bash
# 检查配对文件
ls -la /root/.openclaw/credentials/

# 应该看到：
# feishu-dabai-allowFrom.json
# feishu-xiaozhi-allowFrom.json
# 等

# 查看配对内容
cat /root/.openclaw/credentials/feishu-dabai-allowFrom.json

# 应该包含你的飞书用户 ID
```

**步骤4：测试连接**

在飞书中再次发送消息：

```
发给：大白
消息：你好

预期：大白应该正常回复
```

#### 🧪 验证修复成功

```bash
# 验证所有配对文件
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/credentials/feishu-$agent-allowFrom.json" ]; then
        echo "✅ $agent 已配对"
    else
        echo "❌ $agent 未配对"
    fi
done
```

**成功标志：**
- ✅ 配对文件已生成
- ✅ Agent 可以接收用户消息
- ✅ Agent 可以正常回复

### 7.11 问题10：AGENTS.md 缺失

#### 🔍 问题诊断

**症状：**
- Agent 不知道其他团队成员的存在
- Agent 说找不到其他成员
- 大白想调用小智但不知道 agentId

#### ❌ 错误原因

**根本原因：Agent 工作区缺少 AGENTS.md 文件，或文件内容不完整**

#### ✅ 解决方案

**步骤1：检查 AGENTS.md 文件**

```bash
# 检查每个 Agent 是否有 AGENTS.md
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent AGENTS.md ==="
    if [ -f "/root/.openclaw/agents/$agent/AGENTS.md" ]; then
        echo "文件存在"
        # 检查是否包含其他成员
        if grep -q "xiaozhi\|kai\|ava\|lulu\|dabai" /root/.openclaw/agents/$agent/AGENTS.md; then
            echo "✅ 包含团队成员信息"
        else
            echo "❌ 缺少团队成员信息"
        fi
    else
        echo "❌ 文件缺失"
    fi
    echo ""
done
```

**步骤2：重新创建 AGENTS.md**

参考 [4.4.2 创建 AGENTS.md](#1163-步骤-442创建-agents-md团队成员认知) 重新创建。

**关键点：**
- 主管 Agent（大白）要知道所有成员
- 成员 Agent 至少要知道主管
- 必须包含 agentId 用于 sessions_send 工具
- 格式必须正确（Markdown）

**步骤3：重启 Agent**

```bash
# 重启所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo pkill -f "agent-$agent"
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done
```

#### 🧪 验证修复成功

```bash
# 在飞书中测试协作
# 发给：大白
# 消息：你的团队成员有哪些？

# 预期：大白应该列出所有成员
```

**成功标志：**
- ✅ 每个 Agent 都有 AGENTS.md
- ✅ Agent 知道其他成员
- ✅ Agent 可以调用其他成员

### 7.12 快速诊断脚本

创建完整的诊断脚本：

```bash
cat > /tmp/openclaw-diagnose.sh << 'EOFDIAGNOSE'
#!/bin/bash

echo "=== OpenClaw 多 Agent 完整诊断 ==="
echo ""

ERRORS=0
WARNINGS=0

# 1. 检查进程状态
echo "【1】进程状态检查"
if pgrep -f "openclaw-gateway" > /dev/null; then
    echo "  ✅ Gateway 运行中"
else
    echo "  ❌ Gateway 未运行"
    ERRORS=$((ERRORS+1))
fi

for agent in dabai xiaozhi kai ava lulu; do
    if pgrep -f "agent-$agent" > /dev/null; then
        echo "  ✅ $agent 运行中"
    else
        echo "  ❌ $agent 未运行"
        ERRORS=$((ERRORS+1))
    fi
done
echo ""

# 2. 检查配置文件
echo "【2】配置文件检查"
if cat /root/.openclaw/openclaw.json | jq . > /dev/null 2>&1; then
    echo "  ✅ openclaw.json 语法正确"
else
    echo "  ❌ openclaw.json 语法错误"
    ERRORS=$((ERRORS+1))
fi

# 检查 bindings
BINDINGS_COUNT=$(cat /root/.openclaw/openclaw.json | jq '.bindings | length')
echo "  ✅ bindings 数量: $BINDINGS_COUNT"

# 检查 agentToAgent
AGENT_TO_AGENT=$(cat /root/.openclaw/openclaw.json | jq -r '.tools.agentToAgent.enabled')
if [ "$AGENT_TO_AGENT" = "true" ]; then
    echo "  ✅ agentToAgent 已启用"
else
    echo "  ❌ agentToAgent 未启用"
    ERRORS=$((ERRORS+1)))
fi
echo ""

# 3. 检查飞书连接
echo "【3】飞书连接检查"
if sudo grep -q "ws client ready" /tmp/openclaw-gateway.log 2>/dev/null; then
    echo "  ✅ WebSocket 连接正常"
else
    echo "  ❌ WebSocket 连接异常"
    ERRORS=$((ERRORS+1))
fi
echo ""

# 4. 检查 Agent 配置
echo "【4】Agent 配置检查"
for agent in dabai xiaozhi kai ava lulu; do
    MISSING=0
    [ ! -f "/root/.openclaw/agents/$agent/BOOT.md" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/AGENTS.md" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/agent/models.json" ] && MISSING=$((MISSING+1))
    [ ! -f "/root/.openclaw/agents/$agent/agent/auth-profiles.json" ] && MISSING=$((MISSING+1))
    
    if [ $MISSING -eq 0 ]; then
        echo "  ✅ $agent 配置完整"
    else
        echo "  ⚠️  $agent 缺少 $MISSING 个配置文件"
        WARNINGS=$((WARNINGS+1))
    fi
done
echo ""

# 5. 检查配对状态
echo "【5】配对状态检查"
for agent in dabai xiaozhi kai ava lulu; do
    if [ -f "/root/.openclaw/credentials/feishu-$agent-allowFrom.json" ]; then
        echo "  ✅ $agent 已配对"
    else
        echo "  ⚠️  $agent 未配对"
        WARNINGS=$((WARNINGS+1))
    fi
done
echo ""

# 6. 检查默认模型
echo "【6】模型配置检查"
DEFAULT_MODEL=$(openclaw models list 2>/dev/null | grep "\[default\]" | awk '{print $1}')
if [ -n "$DEFAULT_MODEL" ]; then
    echo "  ✅ 默认模型: $DEFAULT_MODEL"
else
    echo "  ❌ 未设置默认模型"
    ERRORS=$((ERRORS+1))
fi
echo ""

# 总结
echo "=== 诊断总结 ==="
echo "错误数量: $ERRORS"
echo "警告数量: $WARNINGS"
echo ""

if [ $ERRORS -eq 0 ] && [ $WARNINGS -eq 0 ]; then
    echo "✅ 系统状态良好！"
elif [ $ERRORS -eq 0 ]; then
    echo "⚠️  系统基本正常，有 $WARNINGS 个警告需要关注"
else
    echo "❌ 发现 $ERRORS 个错误，请参考第7章解决问题"
fi
EOFDIAGNOSE

chmod +x /tmp/openclaw-diagnose.sh
bash /tmp/openclaw-diagnose.sh
```

### 7.11 问题11：agents.list 配置不生效

#### 🔍 问题诊断

**症状：**
- agents.list 配置后，Agent 无法启动
- workspace 路径不正确
- default Agent 未生效
- 模型配置未应用

#### ❌ 错误原因

**常见问题：**

1. **workspace 路径不存在或权限不足**
   - agents.list 中指定的 workspace 路径不存在
   - OpenClaw 进程无权限访问该目录

2. **配置冲突**：同时使用了 agents.list 和 bindings
   - 不要同时配置 agents.list 和 bindings
   - 选择一种配置方式

3. **model 配置错误**
   - model provider 未配置
   - model ID 不存在

#### ✅ 解决方案

**步骤1：检查 agents.list 配置**

```bash
# 验证 agents.list
cat /root/.openclaw/openclaw.json | jq '.agents.list'

# 预期输出：
# [
#   {
#     "id": "dabai",
#     "name": "大白",
#     "default": true,
#     "workspace": "~/.openclaw/agents/dabai",
#     "model": {"primary": "zhipu/glm-4.7"}
#   },
#   ...
# ]
```

**步骤2：确认 workspace 路径**

```bash
# 检查所有 workspace 是否存在
for agent in dabai xiaozhi kai ava lulu; do
    echo "检查 $agent workspace:"
    WORKSPACE=$(cat /root/.openclaw/openclaw.json | jq -r ".agents.list[] | select(.id==\"$agent\") | .workspace")
    echo "  配置路径: $WORKSPACE"

    # 展开路径中的 ~
    EXPANDED_PATH="${WORKSPACE/#\~/$HOME}"
    echo "  实际路径: $EXPANDED_PATH"

    if [ -d "$EXPANDED_PATH" ]; then
        echo "  ✅ 目录存在"
    else
        echo "  ❌ 目录不存在，正在创建..."
        sudo mkdir -p "$EXPANDED_PATH"
        sudo chown -R $(whoami):$(whoami) "$EXPANDED_PATH"
    fi
    echo ""
done
```

**步骤3：避免配置冲突**

```bash
# ⚠️ 不要同时使用 agents.list 和 bindings

# 检查是否存在冲突
HAS_AGENTS_LIST=$(cat /root/.openclaw/openclaw.json | jq 'has("agents") and (.agents | has("list"))')
HAS_BINDINGS=$(cat /root/.openclaw/openclaw.json | jq 'has("bindings")')

if [ "$HAS_AGENTS_LIST" = "true" ] && [ "$HAS_BINDINGS" = "true" ]; then
    echo "⚠️  检测到配置冲突：同时使用了 agents.list 和 bindings"
    echo "建议：选择一种配置方式"
    echo ""
    echo "方式1：使用 agents.list（推荐）"
    echo "  删除 bindings 配置"
    echo ""
    echo "方式2：使用 bindings（传统）"
    echo "  删除 agents.list 配置"
fi

# 如果选择使用 agents.list，删除 bindings
# cat /root/.openclaw/openclaw.json | jq 'del(.bindings)' | sudo tee /root/.openclaw/openclaw.json > /dev/null
```

**步骤4：验证 model 配置**

```bash
# 检查每个 Agent 的 model 配置
cat /root/.openclaw/openclaw.json | jq '.agents.list[].model'

# 确认 model providers 已配置
for agent in dabai xiaozhi kai ava lulu; do
    echo "=== $agent model 配置 ==="
    WORKSPACE=$(cat /root/.openclaw/openclaw.json | jq -r ".agents.list[] | select(.id==\"$agent\") | .workspace")
    EXPANDED_PATH="${WORKSPACE/#\~/$HOME}"

    if [ -f "$EXPANDED_PATH/agent/models.json" ]; then
        cat "$EXPANDED_PATH/agent/models.json" | jq .
    else
        echo "⚠️  models.json 不存在，需要配置"
    fi
    echo ""
done
```

**步骤5：重启服务**

```bash
# 停止所有服务
sudo pkill -f openclaw
sleep 3

# 重启 Gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'

# 重启所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    WORKSPACE=$(cat /root/.openclaw/openclaw.json | jq -r ".agents.list[] | select(.id==\"$agent\") | .workspace")
    EXPANDED_PATH="${WORKSPACE/#\~/$HOME}"
    sudo -i bash -c "cd $EXPANDED_PATH && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

# 验证 Agent 启动
sleep 5
for agent in dabai xiaozhi kai ava lulu; do
    if pgrep -f "agent-$agent" > /dev/null; then
        echo "✅ $agent Agent 运行中"
    else
        echo "❌ $agent Agent 未运行"
        echo "查看日志: tail -100 /tmp/agent-$agent.log"
    fi
done
```

#### 验证修复

```bash
# 1. 检查所有 Agent 是否运行
openclaw agents list

# 2. 检查 Gateway 日志
tail -50 /tmp/openclaw-gateway.log | grep -E "error|ERROR|agent"

# 3. 测试 Agent 连接
# 在飞书中向每个 Agent 发送测试消息
```

---

### 7.12 问题12：会话混淆或上下文错误

#### 🔍 问题诊断

**症状：**
- Agent 回复上下文错误
- 不同对话的消息混淆
- Agent 记住了其他对话的内容
- Agent 回答不相关的问题

#### ❌ 错误原因

**根本原因：**未配置 `session.dmScope`

当 `session.dmScope` 未正确配置时：
- 不同对话的会话可能共享同一个会话文件
- Agent 可能读取到其他对话的上下文
- 消息路由可能不准确

#### ✅ 解决方案

**步骤1：检查当前 session 配置**

```bash
# 检查是否有 session 配置
cat /root/.openclaw/openclaw.json | jq '.session'

# 如果输出 null 或不存在，说明需要配置
```

**步骤2：添加 session 配置**

```bash
# 备份配置
sudo cp /root/.openclaw/openclaw.json /root/.openclaw/openclaw.json.backup-$(date +%Y%m%d)

# 添加 session 配置
cat /root/.openclaw/openclaw.json | jq '.session = {"dmScope": "per-account-channel-peer"}' | sudo tee /root/.openclaw/openclaw.json > /dev/null

# 验证配置
cat /root/.openclaw/openclaw.json | jq '.session'

# 应该输出：{"dmScope": "per-account-channel-peer"}
```

**步骤3：重启服务**

```bash
# 停止所有服务
sudo pkill -f openclaw
sleep 3

# 重启 Gateway
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'

# 重启所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

# 等待服务启动
sleep 5
```

**步骤4：清理旧会话（可选但推荐）**

```bash
# 备份现有会话
sudo tar -czf /root/openclaw-sessions-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/agents/*/sessions/

# 清理旧会话（如果确认可以清理）
# for agent in dabai xiaozhi kai ava lulu; do
#     sudo rm -rf ~/.openclaw/agents/$agent/sessions/*
# done

echo "旧会话已备份到: /root/openclaw-sessions-backup-$(date +%Y%m%d).tar.gz"
```

**步骤5：验证会话隔离**

```bash
# 1. 查看会话目录结构
ls -la ~/.openclaw/agents/dabai/sessions/

# 2. 会话文件应该以对话ID命名
# 例如：feishu-dabai-ou_xxxxx.jsonl

# 3. 测试会话隔离
# 在不同对话中测试：
# 对话1：问 Agent "我的名字是张三"
# 对话2：问 Agent "我的名字是什么？"
# 对话2 应该不知道对话1 的内容
```

#### 验证修复

```bash
# 测试脚本
cat > /tmp/test-session-isolation.sh << 'EOFTEST'
#!/bin/bash

echo "=== 会话隔离验证测试 ==="
echo ""
echo "请在飞书中进行以下测试："
echo ""
echo "1. 打开与「大白」的对话1"
echo "   发送：记住，我最喜欢的颜色是蓝色"
echo ""
echo "2. 打开与「大白」的对话2（不同的私聊窗口）"
echo "   发送：我最喜欢的颜色是什么？"
echo ""
echo "3. 正确结果："
echo "   - 对话2 中，大白应该不知道答案"
echo "   - 大白会问你最喜欢的颜色是什么"
echo ""
echo "4. 如果大白回答「蓝色」，说明会话隔离失败"
echo "   需要检查 session.dmScope 配置"
echo ""

# 检查配置
echo "当前 session 配置："
cat /root/.openclaw/openclaw.json | jq '.session'
EOFTEST

chmod +x /tmp/test-session-isolation.sh
bash /tmp/test-session-isolation.sh
```

#### 预防措施

**确保 session 配置正确：**

```bash
# 添加到启动检查脚本
cat > /tmp/check-session-config.sh << 'EOFSESSION'
#!/bin/bash

SESSION_CONFIG=$(cat /root/.openclaw/openclaw.json | jq '.session.dmScope')

if [ "$SESSION_CONFIG" != "per-account-channel-peer" ]; then
    echo "⚠️  警告：session.dmScope 未正确配置"
    echo "当前值: $SESSION_CONFIG"
    echo "期望值: per-account-channel-peer"
    echo ""
    echo "建议运行以下命令修复："
    echo "cat /root/.openclaw/openclaw.json | jq '.session = {\"dmScope\": \"per-account-channel-peer\"}' | sudo tee /root/.openclaw/openclaw.json > /dev/null"
else
    echo "✅ session.dmScope 配置正确"
fi
EOFSESSION

chmod +x /tmp/check-session-config.sh
bash /tmp/check-session-config.sh
```

---

### 7.13 问题13：流式输出不工作

**问题描述**：

Agent 回复不是实时显示，而是一次性输出全部内容，用户体验不佳。

**症状**：
- Agent 回复时长时间无响应，然后突然输出全部内容
- Footer 不显示消息生成耗时
- 感觉 Agent "卡住"了

**根本原因**：

1. `streaming` 配置为 `false`
2. `blockStreaming` 配置为 `true`（阻塞流式输出）
3. OpenClaw 版本过旧，不支持流式输出

**诊断步骤**：

```bash
# 检查流式输出配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.streaming'

# 检查流式阻塞配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.blockStreaming'

# 检查 OpenClaw 版本
openclaw --version
```

**解决方案**：

##### 方案 1：启用流式输出

```bash
# 启用流式输出
openclaw config set channels.feishu.streaming true

# 禁用流式阻塞
openclaw config set channels.feishu.blockStreaming false

# 启用 Footer 显示
openclaw config set channels.feishu.footer.elapsed true
openclaw config set channels.feishu.footer.status true

# 重启所有 Agent
sudo systemctl restart openclaw-gateway
sudo systemctl restart openclaw-agent-*
```

##### 方案 2：升级 OpenClaw（如果版本过旧）

```bash
# 停止服务
sudo systemctl stop openclaw-gateway
sudo systemctl stop openclaw-agent-*

# 升级 OpenClaw
npm install -g @larksuite/openclaw@latest

# 重启服务
sudo systemctl start openclaw-gateway
sudo systemctl start openclaw-agent-*
```

**验证修复**：

```bash
# 查看配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu | {streaming, blockStreaming, footer}'

# 预期输出
{
  "streaming": true,
  "blockStreaming": false,
  "footer": {
    "elapsed": true,
    "status": true
  }
}
```

**测试方法**：

1. 在飞书中向 Agent 发送消息
2. 观察回复是否实时显示（逐字显示）
3. 检查 Footer 是否显示耗时和状态

**⚠️ 注意**：流式输出需要 OpenClaw 1.2.0+ 版本支持

---

### 7.14 问题14：群聊中机器人不回复

**问题描述**：

在飞书群聊中 @ 机器人或发送消息，机器人没有任何响应。

**症状**：
- 在群聊中 @ 机器人，没有任何回复
- 私聊正常，但群聊不回复
- 配置了 `requireMention: false` 但仍然不回复

**根本原因**：

1. `requireMention` 配置错误
2. 飞书应用缺少 "im:message.group_at_msg" 权限
3. 事件订阅未开启 `im.message.group_at_msg`
4. 群组 ID 配置错误（仅限 "open" 模式）

**诊断步骤**：

```bash
# 检查 requireMention 配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.requireMention'

# 如果是 "open" 模式，检查群组配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.groupConfig'

# 检查 Agent 日志
sudo journalctl -u openclaw-agent-dabai -n 50 | grep -i "group\|mention"
```

**解决方案**：

##### 方案 1：修复 requireMention 配置

如果 `requireMention` 为 `false`，需要确保有权限：

```bash
# 改为仅在 @ 时回复（推荐）
openclaw config set channels.feishu.requireMention true

# 重启 Agent
sudo systemctl restart openclaw-agent-*
```

##### 方案 2：在飞书开放平台添加权限

1. 访问飞书开放平台：https://open.feishu.cn/
2. 选择对应的应用
3. 进入"权限管理"
4. 确保已开通以下权限：
   - `im:message.group_at_msg` - 接收群组 @ 消息事件
5. 发布新版本（关键步骤！）

##### 方案 3：检查事件订阅

1. 在飞书开放平台，进入"事件与回调"
2. 确保已订阅以下事件：
   - `im.message.receive_v1` - 接收私聊消息
   - `im.message.group_at_msg` - 接收群组 @ 消息
3. 确认使用长连接模式

##### 方案 4：修复群组配置（仅限 "open" 模式）

如果使用 `requireMention: "open"` 模式：

```bash
# 获取群组 ID（从飞书群聊设置中复制）
# 群组 ID 格式：oc_xxxxxxxxx

# 为特定群组配置
openclaw config set channels.feishu.groupConfig.oc_xxxxxxxxx.requireMention true

# 验证配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu.groupConfig'
```

**验证修复**：

```bash
# 查看最终配置
cat /root/.openclaw/openclaw.json | jq '.channels.feishu | {requireMention, groupConfig}'

# 预期输出示例 1（true 模式）
{
  "requireMention": true,
  "groupConfig": null
}

# 预期输出示例 2（open 模式）
{
  "requireMention": "open",
  "groupConfig": {
    "oc_xxxxxxxxx": {
      "requireMention": true
    }
  }
}
```

**测试方法**：

1. 在飞书群聊中 @ 机器人
2. 发送测试消息，如：`@大白 你好`
3. 等待机器人回复

**⚠️ 常见错误**：
- 忘记发布版本（权限和事件订阅不会生效）
- 使用了 `requireMention: false` 但没有申请敏感权限
- 群组 ID 输入错误（区分大小写）

---

**下一步**：完成问题排查后，进入[第8章：维护与优化](#8-维护与优化)

---

## 8. 维护与优化

### 8.1 日常监控

**日常监控脚本** - 一键检查所有服务状态：

```bash
cat > /usr/local/bin/openclaw-healthcheck.sh << 'EOFHEALTH'
#!/bin/bash
# OpenClaw 日常健康检查脚本

echo "============================================================"
echo "  OpenClaw 服务健康检查"
echo "  执行时间: $(date '+%Y-%m-%d %H:%M:%S')"
echo "============================================================"
echo ""

ERRORS=0
WARNINGS=0

# 1. 进程检查
echo "【1】进程状态"
processes=("openclaw-gateway" "openclaw-agent@xiaozhi" "openclaw-agent@dabai" "openclaw-agent@kai" "openclaw-agent@ava" "openclaw-agent@lulu")
for proc in "${processes[@]}"; do
    if systemctl is-active --quiet "$proc"; then
        echo "  ✅ $proc 运行中"
    else
        echo "  ❌ $proc 未运行"
        ERRORS=$((ERRORS+1))
    fi
done
echo ""

# 2. 资源使用
echo "【2】资源使用"
CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
MEM_USAGE=$(free | grep Mem | awk '{printf("%.1f", $3/$2 * 100.0)}')
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | cut -d'%' -f1)

echo "  CPU: ${CPU_USAGE}%"
echo "  内存: ${MEM_USAGE}%"
echo "  磁盘: ${DISK_USAGE}%"

if (( $(echo "$MEM_USAGE > 90" | bc -l) )); then
    echo "  ⚠️  内存使用率过高"
    WARNINGS=$((WARNINGS+1))
fi
if [ "$DISK_USAGE" -gt 90 ]; then
    echo "  ⚠️  磁盘使用率过高"
    WARNINGS=$((WARNINGS+1))
fi
echo ""

# 3. WebSocket 连接
echo "【3】飞书连接"
LOG_FILE="/tmp/openclaw-gateway.log"
if [ -f "$LOG_FILE" ]; then
    if tail -100 "$LOG_FILE" | grep -q "ws client ready"; then
        echo "  ✅ WebSocket 连接正常"
        LAST_WS=$(tail -1000 "$LOG_FILE" | grep "ws client ready" | tail -1)
        echo "  最后连接: $(echo $LAST_WS | awk '{print $1" "$2}')"
    else
        echo "  ❌ WebSocket 连接异常"
        ERRORS=$((ERRORS+1))
    fi
else
    echo "  ❌ 日志文件不存在"
    ERRORS=$((ERRORS+1))
fi
echo ""

# 4. 消息处理统计
echo "【4】消息处理统计"
if [ -f "$LOG_FILE" ]; then
    TODAY=$(date '+%Y-%m-%d')
    TODAY_MSGS=$(grep "$TODAY" "$LOG_FILE" | grep -c "on_message")
    echo "  今日消息数: $TODAY_MSGS"
    
    # 检查错误
    TODAY_ERRORS=$(grep "$TODAY" "$LOG_FILE" | grep -c "ERROR\|WARN")
    if [ "$TODAY_ERRORS" -gt 0 ]; then
        echo "  ⚠️  今日错误数: $TODAY_ERRORS"
        WARNINGS=$((WARNINGS+1))
    else
        echo "  ✅ 无错误记录"
    fi
fi
echo ""

# 5. 日志大小
echo "【5】日志文件大小"
for log in /tmp/openclaw-*.log; do
    if [ -f "$log" ]; then
        SIZE=$(du -h "$log" | awk '{print $1}')
        echo "  $(basename $log): $SIZE"
    fi
done
echo ""

# 6. 模型 API 可用性
echo "【6】模型 API 连接"
if [ -f "/root/.openclaw/agents/xiaozhi/agent/models.json" ]; then
    # 简单的连通性测试
    if timeout 5 openclaw-agent --version > /dev/null 2>&1; then
        echo "  ✅ OpenClaw Agent 可用"
    else
        echo "  ⚠️  OpenClaw Agent 响应超时"
        WARNINGS=$((WARNINGS+1))
    fi
fi
echo ""

# 总结
echo "============================================================"
if [ $ERRORS -eq 0 ] && [ $WARNINGS -eq 0 ]; then
    echo "  ✅ 系统状态优秀"
    exit 0
elif [ $ERRORS -eq 0 ]; then
    echo "  ⚠️  系统正常，有 $WARNINGS 个警告"
    exit 1
else
    echo "  ❌ 发现 $ERRORS 个错误，$WARNINGS 个警告"
    exit 2
fi
EOFHEALTH

chmod +x /usr/local/bin/openclaw-healthcheck.sh
```

**使用方法**：

```bash
# 手动执行检查
openclaw-healthcheck.sh

# 设置定时任务（每小时检查一次）
(crontab -l 2>/dev/null; echo "0 * * * * /usr/local/bin/openclaw-healthcheck.sh >> /var/log/openclaw-healthcheck.log 2>&1") | crontab -
```

---

### 8.2 自动化维护

#### 8.2.1 自动重启脚本

```bash
cat > /usr/local/bin/openclaw-auto-restart.sh << 'EOFRESTART'
#!/bin/bash
# OpenClaw 服务自动重启脚本

LOG_FILE="/var/log/openclaw-auto-restart.log"
MAX_RESTART=3
RESTART_INTERVAL=300  # 5分钟

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

check_and_restart() {
    local service=$1
    if ! systemctl is-active --quiet "$service"; then
        log "检测到 $service 未运行，尝试重启..."
        systemctl restart "$service"
        sleep 5
        
        if systemctl is-active --quiet "$service"; then
            log "✅ $service 重启成功"
            return 0
        else
            log "❌ $service 重启失败"
            return 1
        fi
    fi
}

# 检查 Gateway
check_and_restart "openclaw-gateway"

# 检查所有 Agent
for agent in xiaozhi dabai kai ava lulu; do
    check_and_restart "openclaw-agent@$agent"
done
EOFRESTART

chmod +x /usr/local/bin/openclaw-auto-restart.sh
```

#### 8.2.2 配置备份脚本

```bash
cat > /usr/local/bin/openclaw-backup.sh << 'EOFBACKUP'
#!/bin/bash
# OpenClaw 配置自动备份脚本

BACKUP_DIR="/root/openclaw-backups"
DATE=$(date '+%Y%m%d_%H%M%S')
BACKUP_NAME="openclaw-backup-$DATE.tar.gz"

# 创建备份目录
mkdir -p "$BACKUP_DIR"

# 备份关键配置
tar -czf "$BACKUP_DIR/$BACKUP_NAME" \
    /root/.openclaw/openclaw.json \
    /root/.openclow/agents/*/BOOT.md \
    /root/.openclaw/agents/*/AGENTS.md \
    /root/.openclaw/agents/*/agent/models.json \
    /root/.openclaw/agents/*/agent/auth-profiles.json \
    /root/.openclaw/credentials \
    /etc/systemd/system/openclaw*.service \
    2>/dev/null

if [ $? -eq 0 ]; then
    echo "[$(date)] ✅ 备份成功: $BACKUP_NAME"
    
    # 保留最近7天的备份
    find "$BACKUP_DIR" -name "openclaw-backup-*.tar.gz" -mtime +7 -delete
else
    echo "[$(date)] ❌ 备份失败"
    exit 1
fi
EOFBACKUP

chmod +x /usr/local/bin/openclaw-backup.sh
```

#### 8.2.3 日志轮转配置

```bash
cat > /etc/logrotate.d/openclaw << 'EOFLOG'
/tmp/openclaw-*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0644 root root
    postrotate
        systemctl reload openclaw-gateway > /dev/null 2>&1 || true
    endscript
}
EOFLOG
```

#### 8.2.4 设置定时任务

```bash
# 编辑 crontab
crontab -e

# 添加以下任务：
# 每小时健康检查
0 * * * * /usr/local/bin/openclaw-healthcheck.sh >> /var/log/openclaw-healthcheck.log 2>&1

# 每10分钟检查并重启服务
*/10 * * * * /usr/local/bin/openclaw-auto-restart.sh

# 每天凌晨2点备份配置
0 2 * * * /usr/local/bin/openclaw-backup.sh

# 每天凌晨3点日志轮转（由 logrotate 自动处理）
```

---

### 8.3 性能优化

#### 8.3.1 资源限制优化

如果发现 Agent 占用内存过高，可以调整 systemd 服务限制：

```bash
# 编辑 Gateway 服务
sudo systemctl edit openclaw-gateway

# 添加以下内容：
[Service]
MemoryLimit=512M
CPUQuota=50%
```

```bash
# 编辑 Agent 服务
sudo systemctl edit openclaw-agent@xiaozhi

# 添加以下内容：
[Service]
MemoryLimit=256M
CPUQuota=25%
```

#### 8.3.2 消息处理优化

**调整 compaction.mode**：

在第6章的配置中，我们使用了 `safeguard` 模式。如果你发现处理速度较慢，可以尝试改为 `default` 模式（但有重复输出的风险）：

```json
// /root/.openclaw/agents/xiaozhi/agent/session.json
{
  "compaction": {
    "mode": "default"  // 从 safeguard 改为 default
  }
}
```

**调整 maxTokens**：

如果回答经常被截断，可以增加 maxTokens：

```bash
# 为所有 Agent 设置更大的 token 限制
for agent in dabai xiaozhi kai ava lulu; do
    sudo -u "$agent" openclaw-config set maxTokens 4000
done
```

#### 8.3.3 连接池优化

如果同时有大量用户访问，可以增加飞书连接池大小：

```json
// /root/.openclaw/openclaw.json
{
  "channels": {
    "feishu": {
      "options": {
        "connectionPoolSize": 10,  // 默认5，增加到10
        "messageQueueSize": 100    // 默认50，增加到100
      }
    }
  }
}
```

---

### 8.4 从 bindings 迁移到 agents.list

#### 8.4.1 何时需要迁移

**建议迁移的情况：**
- 新建的多 Agent 系统
- 需要为不同 Agent 使用不同模型
- 希望配置更简洁、更易维护
- 需要更精细的会话隔离

**无需迁移的情况：**
- 现有系统运行稳定
- 不需要 agents.list 的新特性
- 团队熟悉现有配置方式
- 不需要为每个 Agent 设置不同模型

#### 8.4.2 迁移前准备

**备份现有配置：**

```bash
# 1. 备份 openclaw.json
sudo cp /root/.openclaw/openclaw.json /root/.openclaw/openclaw.json.bindings-backup-$(date +%Y%m%d)

# 2. 备份 Agent 工作区
sudo tar -czf /root/openclaw-agents-backup-$(date +%Y%m%d).tar.gz ~/.openclaw/agents/

# 3. 验证备份
ls -lh /root/.openclaw/openclaw.json.bindings-backup-*
ls -lh /root/openclaw-agents-backup-*

echo "✅ 备份完成"
```

**记录当前配置：**

```bash
# 记录当前 bindings 配置
cat /root/.openclaw/openclaw.json | jq '.bindings' > /tmp/bindings-config-backup.json

# 记录当前 Agent 列表
openclaw agents list > /tmp/agents-list-backup.txt

echo "配置已记录到 /tmp/"
```

#### 8.4.3 执行迁移

**步骤1：停止所有服务**

```bash
# 停止所有 OpenClaw 服务
sudo pkill -f openclaw
sleep 3

# 验证已停止
ps aux | grep openclaw | grep -v grep
# 应该没有输出
```

**步骤2：转换配置**

创建迁移脚本：

```bash
cat > /tmp/migrate-to-agents-list.sh << 'EOFMIGRATE'
#!/bin/bash

CONFIG_FILE="/root/.openclaw/openclaw.json"
BACKUP_FILE="/root/.openclaw/openclaw.json.before-migration-$(date +%Y%m%d_%H%M%S)"

echo "=== OpenClaw 配置迁移工具 ==="
echo "从 bindings 迁移到 agents.list"
echo ""

# 备份当前配置
echo "【1】备份当前配置..."
sudo cp $CONFIG_FILE $BACKUP_FILE
echo "✅ 配置已备份到: $BACKUP_FILE"
echo ""

# 生成新的配置
echo "【2】生成新的 agents.list 配置..."
cat $CONFIG_FILE | jq '
  del(.bindings) |
  .agents = {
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
      },
      {
        "id": "kai",
        "name": "Kai",
        "workspace": "~/.openclaw/agents/kai",
        "model": {"primary": "zhipu/glm-4.7"}
      },
      {
        "id": "ava",
        "name": "Ava",
        "workspace": "~/.openclaw/agents/ava",
        "model": {"primary": "zhipu/glm-4.7"}
      },
      {
        "id": "lulu",
        "name": "噜噜",
        "workspace": "~/.openclaw/agents/lulu",
        "model": {"primary": "zhipu/glm-4.7"}
      }
    ]
  } |
  .session = {"dmScope": "per-account-channel-peer"}
' | sudo tee $CONFIG_FILE > /dev/null

if [ $? -eq 0 ]; then
    echo "✅ 新配置已生成"
else
    echo "❌ 配置生成失败"
    exit 1
fi
echo ""

# 验证新配置
echo "【3】验证新配置..."
echo "agents.list:"
cat $CONFIG_FILE | jq '.agents.list'
echo ""
echo "session:"
cat $CONFIG_FILE | jq '.session'
echo ""
echo "channels.feishu.accounts:"
cat $CONFIG_FILE | jq '.channels.feishu.accounts'
echo ""

echo "✅ 迁移完成！"
echo ""
echo "下一步："
echo "1. 检查上述配置是否正确"
echo "2. 运行: sudo pkill -f openclaw"
echo "3. 重启 Gateway 和 Agent"
EOFMIGRATE

chmod +x /tmp/migrate-to-agents-list.sh
```

**步骤3：执行迁移**

```bash
# 执行迁移脚本
bash /tmp/migrate-to-agents-list.sh

# 如果需要手动修改模型配置，可以编辑配置文件
# sudo -e /root/.openclaw/openclaw.json
```

**步骤4：验证和重启**

```bash
# 验证配置语法
cat /root/.openclaw/openclaw.json | jq . > /dev/null
if [ $? -eq 0 ]; then
    echo "✅ JSON 语法正确"
else
    echo "❌ JSON 语法错误，请检查配置"
    exit 1
fi

# 重启 Gateway
echo "重启 Gateway..."
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
sleep 3

# 重启所有 Agent
echo "重启所有 Agent..."
for agent in dabai xiaozhi kai ava lulu; do
    echo "启动 $agent..."
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

# 等待服务启动
sleep 5
```

#### 8.4.4 验证迁移结果

**检查服务状态：**

```bash
# 1. 检查 Gateway
if pgrep -f "openclaw-gateway" > /dev/null; then
    echo "✅ Gateway 运行中"
else
    echo "❌ Gateway 未运行"
    tail -50 /tmp/openclaw-gateway.log
fi

# 2. 检查所有 Agent
for agent in dabai xiaozhi kai ava lulu; do
    if pgrep -f "agent-$agent" > /dev/null; then
        echo "✅ $agent Agent 运行中"
    else
        echo "❌ $agent Agent 未运行"
        echo "查看日志: tail -100 /tmp/agent-$agent.log"
    fi
done
```

**测试功能：**

```bash
# 在飞书中向每个 Agent 发送测试消息
# 确认：
# 1. Agent 能够正常回复
# 2. 上下文隔离正常
# 3. Agent 间通信正常
```

#### 8.4.5 回滚方案

如果迁移后出现问题，可以快速回滚：

```bash
# 停止所有服务
sudo pkill -f openclaw
sleep 3

# 恢复备份配置
LATEST_BACKUP=$(ls -t /root/.openclaw/openclaw.json.bindings-backup-* | head -1)
sudo cp $LATEST_BACKUP /root/.openclaw/openclaw.json

# 重启服务
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
sleep 3

for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done

echo "✅ 已回滚到迁移前配置"
```

#### 8.4.6 迁移后优化

**为不同 Agent 设置不同模型（可选）：**

```bash
# 例如，为需要大量计算的 Agent 使用更强大的模型
cat /root/.openclaw/openclaw.json | jq '
  .agents.list[] |= select(.id == "kai") | .model.primary = "anthropic/gpt-4" |
  .agents.list[] |= select(.id == "xiaozhi") | .model.primary = "zhipu/glm-4-air"
' | sudo tee /root/.openclaw/openclaw.json > /dev/null

# 重启生效
sudo pkill -f openclaw
sleep 3
sudo -i bash -c 'nohup openclaw gateway run > /tmp/openclaw-gateway.log 2>&1 &'
for agent in dabai xiaozhi kai ava lulu; do
    sudo -i bash -c "cd /root/.openclaw/agents/$agent && nohup openclaw-agent start > /tmp/agent-$agent.log 2>&1 &"
    sleep 2
done
```

---

### 8.5 故障恢复

#### 8.5.1 配置回滚

如果配置更改后出现问题，使用备份快速回滚：

```bash
# 列出所有备份
ls -lh /root/openclaw-backups/

# 恢复最新备份
tar -xzf /root/openclaw-backups/openclaw-backup-YYYYMMDD_HHMMSS.tar.gz -C /

# 重启所有服务
systemctl restart openclaw-gateway
for agent in xiaozhi dabai kai ava lulu; do
    systemctl restart "openclaw-agent@$agent"
done
```

#### 8.5.2 紧急修复脚本

```bash
cat > /usr/local/bin/openclaw-emergency-fix.sh << 'EOFEFIX'
#!/bin/bash
# OpenClaw 紧急修复脚本

echo "开始紧急修复..."

# 1. 停止所有服务
systemctl stop openclaw-gateway
for agent in xiaozhi dabai kai ava lulu; do
    systemctl stop "openclaw-agent@$agent"
done

# 2. 备份当前配置
BACKUP_DIR="/root/openclaw-emergency-$(date +%s)"
mkdir -p "$BACKUP_DIR"
cp -r /root/.openclaw "$BACKUP_DIR/"
cp -r /etc/systemd/system/openclaw*.service "$BACKUP_DIR/"

# 3. 恢复基础配置
cd /root/.openclaw
git checkout openclaw.json  # 如果使用 git 管理

# 4. 重启服务
systemctl start openclaw-gateway
sleep 5

for agent in xiaozhi dabai kai ava lulu; do
    systemctl start "openclaw-agent@$agent"
done

# 5. 等待启动
sleep 10

# 6. 检查状态
systemctl status openclaw-gateway
for agent in xiaozhi dabai kai ava lulu; do
    systemctl status "openclaw-agent@$agent"
done

echo "紧急修复完成，备份保存在: $BACKUP_DIR"
EOFEFIX

chmod +x /usr/local/bin/openclaw-emergency-fix.sh
```

#### 8.4.3 常见故障快速恢复

| 故障现象 | 快速恢复命令 |
|---------|-------------|
| WebSocket 断开 | `systemctl restart openclaw-gateway` |
| Agent 无响应 | `systemctl restart openclaw-agent@<agent-name>` |
| 配置错误导致无法启动 | `openclaw-emergency-fix.sh` |
| 日志文件过大 | `logrotate -f /etc/logrotate.d/openclaw` |
| 内存不足 | `systemctl restart openclaw-agent@xiaozhi`（先重启最常用的） |

---

### 8.6 监控告警（可选）

如果你需要更高级的监控，可以集成监控系统：

#### 8.6.1 简单的邮件告警

```bash
cat > /usr/local/bin/openclaw-alert.sh << 'EOFALERT'
#!/bin/bash
# OpenClaw 故障告警脚本

ALERT_EMAIL="your-email@example.com"
HEALTH_CHECK="/usr/local/bin/openclaw-healthcheck.sh"

# 执行健康检查
$HEALTH_CHECK > /tmp/healthcheck-result.txt
EXIT_CODE=$?

# 如果有错误，发送邮件
if [ $EXIT_CODE -ne 0 ]; then
    mail -s "⚠️ OpenClaw 告警" "$ALERT_EMAIL" < /tmp/healthcheck-result.txt
fi
EOFALERT

chmod +x /usr/local/bin/openclaw-alert.sh

# 添加到定时任务（每30分钟检查一次）
(crontab -l 2>/dev/null; echo "*/30 * * * * /usr/local/bin/openclaw-alert.sh") | crontab -
```

#### 8.6.2 Prometheus 监控（高级）

如果使用 Prometheus，可以添加 exporter：

```bash
# 安装 node_exporter（如果还没有）
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.0/node_exporter-1.6.0.linux-amd64.tar.gz
tar xvfz node_exporter-1.6.0.linux-amd64.tar.gz
sudo mv node_exporter-1.6.0.linux-amd64/node_exporter /usr/local/bin/

# 创建 systemd 服务
cat > /etc/systemd/system/node_exporter.service << 'EOF'
[Unit]
Description=Node Exporter

[Service]
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
```

---

### 8.7 维护检查清单

**日常维护**（每天）：
- [ ] 运行 `openclaw-healthcheck.sh` 检查服务状态
- [ ] 查看日志是否有异常：`tail -100 /tmp/openclaw-gateway.log`
- [ ] 检查磁盘空间：`df -h`

**每周维护**（每周日）：
- [ ] 检查备份是否正常创建
- [ ] 清理旧的日志文件
- [ ] 检查系统更新：`apt list --upgradable`

**每月维护**（每月1号）：
- [ ] 审查安全更新
- [ ] 检查 API Key 使用量和额度
- [ ] 优化配置文件
- [ ] 测试故障恢复流程

---

### 8.8 使用诊断命令

OpenClaw 和飞书官方提供了多种诊断工具，帮助快速发现和解决问题。

#### 步骤 1：使用飞书内置诊断命令

OpenClaw Gateway 提供了内置的诊断命令，可以在飞书中直接使用。

##### 1.1 启动检查

```bash
# 在飞书中向 Gateway 发送
/feishu start
```

**功能**：
- 自动检查 OpenClaw 安装状态
- 验证配置文件是否存在
- 检查 Gateway 连接状态
- 显示 Agent 列表

**输出示例**：
```
✅ OpenClaw 已安装
✅ 配置文件存在：/root/.openclaw/openclaw.json
✅ Gateway 运行中
✅ 已配置 5 个 Agent
```

##### 1.2 完整诊断

```bash
# 在飞书中向 Gateway 发送
/feishu doctor
```

**功能**：
- 全面检查系统状态
- 检查飞书连接
- 验证权限配置
- 检查事件订阅状态
- 发现常见问题

**输出示例**：
```
============================================================
OpenClaw 诊断报告
============================================================

✅ OpenClaw 版本：v1.2.3
✅ 配置文件：/root/.openclaw/openclaw.json
✅ Gateway 状态：运行中
✅ Agent 数量：5
✅ 飞书连接：正常
⚠️  权限缺失：im:resource
✅ 事件订阅：已启用
✅ agentToAgent：已启用

============================================================
发现问题：1 个
============================================================
```

##### 1.3 批量用户授权

```bash
# 在飞书中向 Gateway 发送
/feishu auth
```

**功能**：
- 查看未授权用户列表
- 批量发送授权邀请
- 管理用户访问权限

**使用场景**：
- 新添加用户后批量授权
- 检查哪些用户未授权
- 清理过期授权

---

#### 步骤 2：使用独立诊断工具

飞书官方提供了独立的诊断工具包 `@larksuite/openclaw-lark-tools`，功能更强大。

##### 2.1 安装诊断工具

```bash
# 全局安装
npm install -g @larksuite/openclaw-lark-tools

# 或使用 npx（无需安装）
npx @larksuite/openclaw-lark-tools --help
```

##### 2.2 运行诊断

```bash
# 基础诊断
npx @larksuite/openclaw-lark-tools doctor

# 自动修复问题
npx @larksuite/openclaw-lark-tools doctor --fix

# 详细输出
npx @larksuite/openclaw-lark-tools doctor --verbose
```

**诊断内容**：
- OpenClaw 安装检查
- 配置文件语法验证
- 飞书应用权限检查
- 事件订阅状态验证
- 网络连接测试
- Agent 状态检查

**输出示例**：
```
============================================================
OpenClaw 飞书插件诊断工具
============================================================

检查 OpenClaw 安装...
  ✅ OpenClaw 已安装：v1.2.3
  ✅ npm 版本：9.8.1
  ✅ Node.js 版本：18.19.0

检查配置文件...
  ✅ 配置文件存在：/root/.openclaw/openclaw.json
  ✅ JSON 语法正确
  ✅ agents.list 配置有效
  ✅ session.dmScope 已配置

检查飞书连接...
  ✅ 飞书 API 可访问
  ✅ WebSocket 连接正常
  ✅ 所有账号已认证

检查权限配置...
  ✅ im:message 已开通
  ✅ im:chat 已开通
  ✅ im:message.receive_v1 已开通
  ⚠️  im:resource 未开通（推荐）
  ✅ im:message.group_at_msg 已开通

检查事件订阅...
  ✅ im.message.receive_v1 已订阅
  ✅ im.message.group_at_msg 已订阅

检查 Agent 状态...
  ✅ dabai 运行中
  ✅ xiaozhi 运行中
  ✅ kai 运行中
  ✅ ava 运行中
  ✅ lulu 运行中

============================================================
诊断完成：发现问题 1 个
============================================================

建议修复：
1. 添加 im:resource 权限以支持文件和图片访问
   访问：https://open.feishu.cn/app/YOUR_APP_ID/permission
```

##### 2.3 自动修复

```bash
# 自动修复发现的问题
npx @larksuite/openclaw-lark-tools doctor --fix
```

**可自动修复的问题**：
- 配置文件格式问题
- 文件权限问题
- 日志文件清理
- 临时文件清理

**无法自动修复的问题**：
- 飞书应用权限（需要手动在开放平台添加）
- 网络连接问题
- API Key 配置错误

---

#### 步骤 3：查看系统信息

```bash
# 查看基本信息
npx @larksuite/openclaw-lark-tools info

# 查看所有信息（包括敏感信息）
npx @larksuite/openclaw-lark-tools info --all
```

**输出示例**：
```
============================================================
OpenClaw 系统信息
============================================================

OpenClaw 版本：v1.2.3
安装路径：/usr/local/lib/node_modules/@larksuite/openclaw
配置文件：/root/.openclaw/openclaw.json
Gateway PID：12345
Agent 数量：5

飞书账号：
  - dabai (cli_XXXXXXXXXX)
  - xiaozhi (cli_XXXXXXXXXX)
  - kai (cli_XXXXXXXXXX)
  - ava (cli_XXXXXXXXXX)
  - lulu (cli_XXXXXXXXXX)

模型配置：
  - dabai: zhipu/glm-4.7
  - xiaozhi: zhipu/glm-4.7
  - kai: zhipu/glm-4.7
  - ava: zhipu/glm-4.7
  - lulu: zhipu/glm-4.7
```

---

#### 诊断工具使用场景

##### 场景 1：新系统部署后验证

```bash
# 运行完整诊断
npx @larksuite/openclaw-lark-tools doctor

# 检查所有 Agent 状态
sudo systemctl status openclaw-gateway openclaw-agent-*

# 测试飞书连接
/feishu start
```

##### 场景 2：升级后检查兼容性

```bash
# 升级 OpenClaw
npm install -g @larksuite/openclaw@latest

# 运行诊断检查兼容性
npx @larksuite/openclaw-lark-tools doctor

# 查看版本信息
openclaw --version
npx @larksuite/openclaw-lark-tools info
```

##### 场景 3：排查连接问题

```bash
# 检查飞书连接
/feishu doctor

# 查看详细日志
sudo journalctl -u openclaw-gateway -n 100 | grep -i "error\|feishu"

# 测试网络连接
ping api.feishu.cn
curl -I https://api.feishu.cn
```

##### 场景 4：日常健康检查

```bash
# 每天运行一次（添加到 crontab）
# crontab -e
# 添加：0 9 * * * /usr/local/bin/openclaw-healthcheck.sh

# 手动运行健康检查
bash /usr/local/bin/openclaw-healthcheck.sh

# 使用诊断工具
npx @larksuite/openclaw-lark-tools doctor
```

---

#### 诊断工具对比

| 工具 | 位置 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| `/feishu start` | 飞书中 | 快速、便捷 | 功能简单 | 日常快速检查 |
| `/feishu doctor` | 飞书中 | 无需 SSH | 功能受限 | 飞书中直接诊断 |
| `npx doctor` | 命令行 | 功能完整、详细 | 需要 SSH | 深度排查问题 |
| `healthcheck.sh` | 命令行 | 可定制 | 需要配置 | 自动化监控 |

---

#### 诊断最佳实践

1. **定期诊断**：每周运行一次完整诊断
2. **问题记录**：将诊断结果保存到日志文件
3. **自动修复**：优先使用 `--fix` 参数自动修复问题
4. **权限检查**：每次修改飞书应用配置后运行诊断
5. **升级检查**：升级 OpenClaw 后立即运行诊断

---

## 🎉 恭喜完成配置！

你已经成功配置了一个完整的 OpenClaw 多 Agent 系统！

### 你现在拥有的功能：

1. ✅ **5 个 AI Agent**：大白（主管）、小智（生活助理）、Kai（工作助理）、Ava（自媒体助理）、噜噜（电子宠物）
2. ✅ **飞书集成**：每个 Agent 都有独立的飞书机器人
3. ✅ **Agent 间协作**：通过 agentToAgent 工具实现相互通信
4. ✅ **完整监控**：健康检查、自动备份、日志轮转
5. ✅ **故障恢复**：快速诊断和修复机制

### 下一步建议：

1. **测试功能**：给每个 Agent 发送消息，测试其功能
2. **自定义角色**：根据需求修改 BOOT.md 和 SOUL.md
3. **优化配置**：根据实际使用情况调整性能参数
4. **添加新 Agent**：参考本指南扩展更多 Agent

### 需要帮助？

如果遇到问题，请参考：
- **第7章**：常见问题排查（10大问题及解决方案）
- **诊断脚本**：运行 `/tmp/openclaw-diagnose.sh` 快速诊断
- **官方文档**：https://github.com/junge-ai/openclaw

---

**祝你使用愉快！** 🚀

如有任何问题或建议，欢迎反馈！
