# 飞书部署流程（Docker 形式）

这份流程适用于当前仓库版本 `v2026.3.7`，目标是把 OpenClaw Gateway 以 Docker 方式跑起来，并接入飞书（Feishu/Lark）机器人。

## 0. 你先准备的东西

- 飞书（或 Lark）开放平台里的应用 `App ID`（如 `cli_xxx`）
- 对应 `App Secret`
- 已完成飞书应用的机器人能力开启、事件订阅（推荐 WebSocket 模式）
- 一台可运行 Docker / Docker Compose 的机器

参考官方文档：

- `docs/channels/feishu.md`
- `docs/install/docker.md`（如果你后续想对齐官方 Docker 安装细节）

## 1. 目录与模板文件

本目录提供 3 个文件：

- `docker-compose.feishu.yml`：最小可用 compose 模板
- `.env.feishu.example`：环境变量示例
- `openclaw.feishu.json`：飞书通道配置示例

建议你复制后改名使用：

```bash
cp .env.feishu.example .env.feishu
```

## 2. 启动步骤

在本目录执行：

```bash
# 1) 准备环境变量
cp .env.feishu.example .env.feishu
# 编辑 .env.feishu，把 FEISHU_APP_ID / FEISHU_APP_SECRET / OPENCLAW_GATEWAY_TOKEN 改成你的值

# 2) 准备配置文件目录
mkdir -p ./data/openclaw
cp ./openclaw.feishu.json ./data/openclaw/openclaw.json

# 3) 启动网关
docker compose --env-file .env.feishu -f docker-compose.feishu.yml up -d

# 4) 看日志
docker compose --env-file .env.feishu -f docker-compose.feishu.yml logs -f openclaw-gateway
```

## 3. 验证是否成功

1. 网关健康检查：访问 `http://<你的主机>:18789/healthz`
2. 飞书给机器人发私聊消息
3. 首次消息若走配对（`dmPolicy=pairing`）会收到配对码
4. 在容器里执行批准配对：

```bash
docker compose --env-file .env.feishu -f docker-compose.feishu.yml exec openclaw-gateway \
  node dist/index.js pairing approve feishu <配对码>
```

## 4. 常见坑位

- 容器能起来但收不到飞书消息：优先检查飞书事件订阅是否选了“长连接（WebSocket）”，以及 App 是否发布。
- 配置了 `loopback` 导致外部访问不到：Docker 部署一般使用 `--bind lan`（本模板已设置）。
- 忘记配置网关鉴权：生产环境请务必设置 `OPENCLAW_GATEWAY_TOKEN` 或密码鉴权。
- Lark 国际版租户：把 `channels.feishu.domain` 改为 `lark`。

## 5. 需要你和我一起确认的决策项

先给你默认建议（推荐值），你确认后我可以继续帮你把模板改成你的最终版：

1. 网关暴露方式：`lan`（推荐，内网/反向代理场景）还是 `loopback`（仅本机）
2. 飞书域名：`feishu`（中国区）还是 `lark`（国际区）
3. DM 安全策略：`pairing`（推荐，默认更安全）还是 `open`（任何私聊都可触发）
4. 数据目录：是否使用当前目录 `./data/openclaw` 持久化
5. 镜像来源：先用 `openclaw:local`（需你本地 build），还是我再给你写成远程镜像 tag 形式
