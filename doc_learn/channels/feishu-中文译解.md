# Feishu 文档中文译解

原文：`/home/tjq/桌面/openclaw/docs/channels/feishu.md`

说明：这是按原文结构整理的中文译文 + 解读版，便于你本地部署和排障。

## Feishu 机器人（译文）

Feishu（Lark）是企业协作聊天平台。OpenClaw 的这个插件通过 Feishu 的 WebSocket 事件订阅接收消息，因此通常不需要对公网暴露 webhook。

解读：

- 对你本地服务器部署最友好的是 `connectionMode: websocket`。
- 你可以在内网运行网关，不必先处理公网回调地址。

## 必需插件（译文）

安装 Feishu 插件：

```bash
openclaw plugins install @openclaw/feishu
```

如果你是本地源码运行：

```bash
openclaw plugins install ./extensions/feishu
```

解读：

- `openclaw` 主程序和 `feishu` 插件是分离的。
- 用源码部署时，第二条命令最稳。

## 快速开始（译文）

有两种方式添加 Feishu 渠道。

### 方式 1：onboarding 向导（推荐）

```bash
openclaw onboard
```

向导会引导你：

1. 创建飞书应用并拿到凭据
2. 配置 App ID / App Secret
3. 启动 gateway

配置后检查：

- `openclaw gateway status`
- `openclaw logs --follow`

### 方式 2：CLI 手动配置

```bash
openclaw channels add
```

选择 Feishu 后输入 App ID 和 App Secret。

解读：

- 新手推荐向导；已部署好主环境后可直接 `channels add`。

## 第 1 步：创建飞书应用（译文）

1. 登录飞书开放平台 `https://open.feishu.cn/app`
2. 创建企业自建应用
3. 记录 **App ID**（`cli_xxx`）与 **App Secret**
4. 在权限里批量导入原文给出的 scopes
5. 开启 Bot 能力
6. 事件订阅选择“长连接接收事件（WebSocket）”，并添加 `im.message.receive_v1`
7. 发布应用并等待审批

解读：

- 你最容易漏的是：
  1. 没发布应用
  2. 漏了 `im.message.receive_v1`
  3. 网关没启动就去保存长连接配置
- 这三个问题会导致“机器人不收消息”。

## 第 2 步：配置 OpenClaw（译文）

可在 `~/.openclaw/openclaw.json` 中配置：

```json5
{
  channels: {
    feishu: {
      enabled: true,
      dmPolicy: "pairing",
      accounts: {
        main: {
          appId: "cli_xxx",
          appSecret: "xxx",
          botName: "My AI assistant",
        },
      },
    },
  },
}
```

如果你使用 `connectionMode: "webhook"`，还需要 `verificationToken`。

环境变量方式：

```bash
export FEISHU_APP_ID="cli_xxx"
export FEISHU_APP_SECRET="xxx"
```

Lark（国际版）租户设置：

```json5
{
  channels: {
    feishu: {
      domain: "lark",
    },
  },
}
```

解读：

- 你当前本地 Docker 场景，优先 `websocket`，不用先做 webhook。
- 国际版企业要把 `domain` 改成 `lark`。
- `dmPolicy` 默认 `pairing`，安全性更高。

## 额度优化参数（译文）

- `typingIndicator`（默认 `true`）：设为 `false` 可减少“正在输入”调用
- `resolveSenderNames`（默认 `true`）：设为 `false` 可减少用户资料查询调用

解读：

- 如果你遇到 API 配额压力，优先关这两个。

## 第 3 步：启动与测试（译文）

```bash
openclaw gateway
```

然后在飞书里给机器人发消息。

默认第一次会返回配对码，执行：

```bash
openclaw pairing approve feishu <CODE>
```

解读：

- 这是 OpenClaw 的默认安全门槛，避免陌生人直接触发 agent。

## 通道概览（译文）

- Feishu bot 由 gateway 统一管理
- 回包会稳定返回 Feishu（确定性路由）
- 私聊与群聊会话隔离
- WebSocket 长连接无需公网 URL

## 访问控制（译文）

### 私聊

- 默认：`dmPolicy: "pairing"`
- 配对命令：

```bash
openclaw pairing list feishu
openclaw pairing approve feishu <CODE>
```

- 白名单模式：`channels.feishu.allowFrom`

### 群聊

- `groupPolicy`：`open` / `allowlist` / `disabled`
- `groups.<chat_id>.requireMention`：是否必须 @ 机器人

解读：

- 企业群建议从 `requireMention: true` 开始，减少误触发与噪音。

## 群配置示例（译文）

1. 允许所有群，默认需 @
2. 指定群可不 @
3. 只允许指定群（`groupAllowFrom`）
4. 对指定群再叠加发送者白名单（`groups.<chat_id>.allowFrom`）

解读：

- `groupAllowFrom` 控“群级准入”，`groups.<chat_id>.allowFrom` 控“群内谁能触发”。

## 如何拿到群/用户 ID（译文）

- 群 ID：`oc_xxx`
- 用户 Open ID：`ou_xxx`

推荐方式：启动网关后，通过 `openclaw logs --follow` 直接看事件日志中的 `chat_id` / `open_id`。

## 常用命令（译文）

- `/status`：查看状态
- `/reset`：重置会话
- `/model`：查看/切换模型

说明：飞书暂无原生命令菜单，需要文本输入命令。

## 网关管理命令（译文）

- `openclaw gateway status`
- `openclaw gateway install`
- `openclaw gateway stop`
- `openclaw gateway restart`
- `openclaw logs --follow`

## 排障（译文）

### 群里不响应

1. 机器人是否已进群
2. 是否 @ 机器人（默认需要）
3. `groupPolicy` 是否误设为 `disabled`
4. 查看日志

### 收不到消息

1. 应用是否发布/审批通过
2. 是否订阅 `im.message.receive_v1`
3. 是否启用长连接
4. 权限是否完整
5. gateway 是否运行
6. 查看日志

### App Secret 泄漏

1. 飞书平台重置 Secret
2. 更新 OpenClaw 配置
3. 重启 gateway

### 发送失败

1. 检查 `im:message:send_as_bot` 权限
2. 检查应用是否已发布
3. 看日志细节

## 高级配置（译文）

### 多账号

支持 `channels.feishu.accounts` 配置多个账号，`defaultAccount` 决定默认出站账号。

### 消息限制

- `textChunkLimit`：文本分片大小（默认 2000）
- `mediaMaxMb`：媒体大小限制（默认 30MB）

### 流式输出

- `streaming`：是否启用卡片流式输出
- `blockStreaming`：是否启用块级流式

### 多 Agent 路由

通过 `bindings` 可以把不同飞书用户或群路由到不同 agent：

- `match.channel = "feishu"`
- `match.peer.kind = "direct" | "group"`
- `match.peer.id = ou_xxx | oc_xxx`

解读：

- 这非常适合你在同一个网关里做“团队/场景隔离”。

## 配置参考（中文表）

| 配置项 | 含义 | 默认值 |
|---|---|---|
| `channels.feishu.enabled` | 是否启用飞书通道 | `true` |
| `channels.feishu.domain` | API 域（`feishu`/`lark`） | `feishu` |
| `channels.feishu.connectionMode` | 事件接收模式 | `websocket` |
| `channels.feishu.defaultAccount` | 默认出站账号 | `default` |
| `channels.feishu.verificationToken` | webhook 模式校验 token | - |
| `channels.feishu.webhookPath` | webhook 路径 | `/feishu/events` |
| `channels.feishu.webhookHost` | webhook 绑定地址 | `127.0.0.1` |
| `channels.feishu.webhookPort` | webhook 端口 | `3000` |
| `channels.feishu.accounts.<id>.appId` | 飞书应用 ID | - |
| `channels.feishu.accounts.<id>.appSecret` | 飞书应用 Secret | - |
| `channels.feishu.accounts.<id>.domain` | 账号级域名覆盖 | `feishu` |
| `channels.feishu.dmPolicy` | 私聊策略 | `pairing` |
| `channels.feishu.allowFrom` | 私聊白名单（open_id） | - |
| `channels.feishu.groupPolicy` | 群聊策略 | `open` |
| `channels.feishu.groupAllowFrom` | 群白名单 | - |
| `channels.feishu.groups.<chat_id>.requireMention` | 群消息是否必须 @ | `true` |
| `channels.feishu.groups.<chat_id>.enabled` | 是否启用该群 | `true` |
| `channels.feishu.textChunkLimit` | 文本分片长度 | `2000` |
| `channels.feishu.mediaMaxMb` | 媒体体积限制（MB） | `30` |
| `channels.feishu.streaming` | 是否开启流式卡片 | `true` |
| `channels.feishu.blockStreaming` | 是否开启块级流式 | `true` |

## dmPolicy 参考（译文）

- `pairing`：默认；陌生用户先拿配对码，再审批
- `allowlist`：仅 `allowFrom` 里的用户可聊
- `open`：允许所有用户（需在 allowlist 含 `"*"`）
- `disabled`：禁用私聊

## 支持的消息类型（译文）

接收：

- 文本
- 富文本（post）
- 图片
- 文件
- 音频
- 视频
- 表情贴纸

发送：

- 文本
- 图片
- 文件
- 音频
- 富文本（部分支持）

## 面向你当前部署的落地建议（解读）

1. 本地服务器先用 `websocket + pairing + lan`。
2. 先只开一个账号 `accounts.main`，稳定后再做多账号。
3. 群聊先保持默认“必须 @”，避免机器人在群里刷屏。
4. 生产环境把 App Secret 和 Gateway Token 放进环境变量，不写死在仓库文件。
