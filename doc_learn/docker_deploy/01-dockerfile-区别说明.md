# Dockerfile 区别说明（OpenClaw）

本文对比仓库中 4 个 Dockerfile：

- `Dockerfile`
- `Dockerfile.sandbox`
- `Dockerfile.sandbox-browser`
- `Dockerfile.sandbox-common`

## 一句话结论

- `Dockerfile`：主应用镜像（用于运行 OpenClaw Gateway/CLI，偏生产部署）
- `Dockerfile.sandbox`：最小沙箱基础镜像（给执行环境用，不是主服务）
- `Dockerfile.sandbox-browser`：带浏览器能力的沙箱镜像（适合 browser 自动化）
- `Dockerfile.sandbox-common`：在某个沙箱基础镜像上叠加开发工具链（node/pnpm/bun/brew 等）

## 详细对比

| 文件 | 主要用途 | 基础镜像 | 关键内容 | 适用场景 |
|---|---|---|---|---|
| `Dockerfile` | 构建并运行 OpenClaw 主程序 | `node:22-bookworm` / `node:22-bookworm-slim`（可选） | 多阶段构建；`pnpm build` + `pnpm ui:build`；最终以 `node` 非 root 用户运行；默认启动 `openclaw gateway`；包含 healthcheck | 正式部署 Gateway、CI 产物镜像 |
| `Dockerfile.sandbox` | 通用最小沙箱 | `debian:bookworm-slim` | 安装 bash/curl/git/jq/python3/ripgrep；创建 `sandbox` 用户；`sleep infinity` 常驻 | 需要一个轻量命令执行环境 |
| `Dockerfile.sandbox-browser` | 浏览器沙箱 | `debian:bookworm-slim` | 额外安装 chromium/xvfb/x11vnc/novnc/websockify；暴露 `9222/5900/6080`；自定义 browser 入口脚本 | 需要图形浏览器或 CDP/VNC 自动化 |
| `Dockerfile.sandbox-common` | 沙箱增强层 | 默认 `openclaw-sandbox:bookworm-slim`（可通过 `BASE_IMAGE` 覆盖） | 安装大量构建/开发依赖（nodejs/npm/python3/golang/rust/cargo 等）；可选安装 pnpm、bun、homebrew | 统一的“重工具链”沙箱基底 |

## 依赖体积与能力取舍

- 体积从小到大通常是：
  1. `Dockerfile.sandbox`
  2. `Dockerfile.sandbox-browser`
  3. `Dockerfile.sandbox-common`
  4. `Dockerfile`（构建产物 + node_modules，常较大）
- 能力越多镜像越大，建议按用途拆分，不要“一镜像全包”。

## 典型使用方式

### 1) 主服务部署（推荐使用 `Dockerfile`）

```bash
docker build -t openclaw:local .
docker run --rm -it -p 18789:18789 openclaw:local
```

可选参数：

- `--build-arg OPENCLAW_VARIANT=slim`：使用更轻的运行基础层
- `--build-arg OPENCLAW_INSTALL_BROWSER=1`：预装 Playwright Chromium 相关依赖
- `--build-arg OPENCLAW_INSTALL_DOCKER_CLI=1`：在容器中安装 Docker CLI

### 2) 纯命令沙箱（`Dockerfile.sandbox`）

```bash
docker build -f Dockerfile.sandbox -t openclaw-sandbox:bookworm-slim .
```

### 3) 浏览器沙箱（`Dockerfile.sandbox-browser`）

```bash
docker build -f Dockerfile.sandbox-browser -t openclaw-sandbox-browser:bookworm-slim .
```

### 4) 在沙箱上叠加工具链（`Dockerfile.sandbox-common`）

```bash
docker build -f Dockerfile.sandbox-common \
  --build-arg BASE_IMAGE=openclaw-sandbox:bookworm-slim \
  -t openclaw-sandbox-common:bookworm-slim .
```

## 如何选择

- 你要部署 OpenClaw 服务：选 `Dockerfile`
- 你只要最小执行环境：选 `Dockerfile.sandbox`
- 你要浏览器自动化环境：选 `Dockerfile.sandbox-browser`
- 你要给沙箱加完整工具链：选 `Dockerfile.sandbox-common`

## 后续建议（这个目录可以继续放）

- `docker-compose` 示例
- 生产部署参数模板（环境变量、卷、网络）
- 常见故障排查（端口、权限、bind 模式、healthcheck）
- 飞书部署流程：`./feishu/README.md`
