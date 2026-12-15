# agent-sandbox 0.0.4

Linux 图形桌面容器：浏览器看桌面、Chrome 远程调试、单独查看并可点击 Chrome 画面。工作目录为 `/home/workspace`。

让 AI 协助操作前，请先让它阅读 [`AGENTS.md`](./AGENTS.md)（容器内语言、浏览器、终端、截图与键鼠约定）。

- **桌面**：浏览器打开 noVNC，默认 `1920×1080`
- **Chrome**：容器内 CDP `127.0.0.1:9222`，供自动化
- **Chrome 画面**：9333 端口单独查看，可点击操作
- **SSH**：开机自启 `sshd`（默认 `22`），供 Cursor / VS Code / JetBrains 等 IDE Remote SSH

## 快速开始（公开镜像）

镜像地址：`registry.cn-hangzhou.aliyuncs.com/agent-components/agent-sandbox:0.0.4`（公开拉取一般无需登录）。

```bash
docker pull registry.cn-hangzhou.aliyuncs.com/agent-components/agent-sandbox:0.0.4

docker rm -f agent-sandbox-test 2>/dev/null
docker run -d --name agent-sandbox-test --hostname desktop --shm-size=1g -m 2g \
  --security-opt seccomp=unconfined \
  -p 6080:6080 -p 9333:9333 -p 2222:22 \
  -v agent-sandbox-data:/data \
  -e NOVNC_TOKEN=local-novnc-token \
  -e CDP_VIEW_TOKEN=local-cdp-token \
  -e SSH_PASSWORD=local-ssh-pass \
  registry.cn-hangzhou.aliyuncs.com/agent-components/agent-sandbox:0.0.4
```

`-v agent-sandbox-data:/data` 把整盘 `/data` 挂成卷，容器删掉后 Chrome 配置、下载等仍在（见「持久化 `/data`」）。

- `SSH_PASSWORD` / `SSH_AUTHORIZED_KEYS`：至少配置一种，否则 sshd 会起但无法登录（也可用卷内 `/data/ssh/authorized_keys`）。

可选：再挂自备书签（见「默认书签」）：

```bash
  -v "$PWD/Bookmarks:/usr/local/share/google-chrome-cdp/Default/Bookmarks:ro" \
```

## 访问

| 入口          | 地址                                                                                                                                                                                                                                               |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 桌面（noVNC） | [https://127.0.0.1:6080/vnc_lite.html?autoconnect=1&reconnect=1&resize=scale&path=websockify%3Ftoken%3Dlocal-novnc-token](https://127.0.0.1:6080/vnc_lite.html?autoconnect=1&reconnect=1&resize=scale&path=websockify%3Ftoken%3Dlocal-novnc-token) |
| Chrome 画面   | [http://127.0.0.1:9333/?token=local-cdp-token&click=1](http://127.0.0.1:9333/?token=local-cdp-token&click=1)                                                                                                                                       |
| SSH           | `ssh -p 2222 root@127.0.0.1`（示例把容器 22 映射到宿主机 2222）                                                                                                                                                                                    |

- noVNC 为自签证书，浏览器需放行。
- 上传本机文件：把文件拖进桌面，或在桌面里粘贴已复制的文件（Command+V / Ctrl+V，和贴文字同一快捷键）。保存到 `/data/uploads`（随 `/data` 卷保留）。文件管理器侧栏有「上传文件」。
- 下载单个文件：在文件管理器里右键该文件，选「下载到本机」。只对一个普通文件出现；多选或文件夹没有这项。文件需在 `/data` 或 `/home/workspace` 下。由桌面页面拉取，中断后从已收到的位置续传，完成后再保存到本机。
- 中文输入：本机输入法切到英文，在桌面里按 **Ctrl+Shift**（或短按左侧 Shift）打开拼音。从本机复制的中文可直接 Command+V / Ctrl+V 贴进桌面。
- 默认不自动开 Chrome；设 `SANDBOX_AUTO_START_CHROME=1` 可开机自启。`launch-chrome-cdp` 只打开 Chrome 并监听容器内 CDP `127.0.0.1:9222`，不会 attach。页面操作由调用方的 `@playwright/mcp`（`--cdp-endpoint=http://127.0.0.1:9222`）负责。

## 端口

| 端口 | 用途                                  |
| ---- | ------------------------------------- |
| 6080 | noVNC HTTPS                           |
| 9333 | chrome-cdp-view MJPEG（需 `?token=`） |
| 22   | SSH（建议宿主机映射如 `-p 2222:22`）  |

## 环境变量

| 变量                        | 必需 | 说明                                                       |
| --------------------------- | ---- | ---------------------------------------------------------- |
| `NOVNC_TOKEN`               | 是   | noVNC 登录 token；缺则退出                                 |
| `CDP_VIEW_TOKEN`            | 是   | chrome-cdp-view（9333）访问 token；缺则退出                |
| `SANDBOX_AUTO_START_CHROME` | 否   | `1` 开机执行 `launch-chrome-cdp`；默认不自动启动           |
| `SANDBOX_DISPLAY_WIDTH`     | 否   | 桌面 / Chrome 宽度，默认 `1920`                            |
| `SANDBOX_DISPLAY_HEIGHT`    | 否   | 桌面 / Chrome 高度，默认 `1080`                            |
| `LOG_DIR`                   | 否   | 日志目录，默认 `/data/log`                                 |
| `npm_config_cache`          | 否   | npm cache，默认 `/data/npm`                                |
| `npm_config_prefix`         | 否   | `npm i -g` 前缀，默认 `/data/npm-global`                   |
| `PLAYWRIGHT_MCP_OUTPUT_DIR` | 否   | `@playwright/mcp` 产物目录，默认 `/data/.playwright-cli`   |
| `SSH_PASSWORD`              | 否\* | root 密码；设置后启用密码登录                              |
| `SSH_AUTHORIZED_KEYS`       | 否\* | 写入 `/root/.ssh/authorized_keys` 的公钥（可多行）         |
| `SSH_PORT`                  | 否   | 容器内 sshd 端口，默认 `22`                                |
| `SANDBOX_UPLOAD_DIR`        | 否   | 页面上传目录，默认 `/data/uploads`                         |
| `SANDBOX_UPLOAD_MAX_BYTES`  | 否   | 单个上传或下载的大小上限，默认 `209715200`（200MB）        |
| `SANDBOX_DOWNLOAD_ROOTS`    | 否   | 允许右键下载的目录，冒号分隔，默认 `/data:/home/workspace` |

\* SSH 需密码、环境变量公钥或 `/data/ssh/authorized_keys` 至少一种。

## 持久化 `/data`

需要保留的数据放在 `/data` 下，并把整个 `/data` 挂到卷或宿主机目录，这样换镜像、删容器也不会丢：

| 路径                    | 内容                                                         |
| ----------------------- | ------------------------------------------------------------ |
| `/data/google-chrome`   | Chrome CDP `user-data-dir`（配置、书签等）                   |
| `/data/chrome-cache`    | Chrome `--disk-cache-dir`                                    |
| `/data/downloads`       | Chrome 下载目录；截图等也可写这里                            |
| `/data/uploads`         | 从 noVNC 页面上传的本机文件（`SANDBOX_UPLOAD_DIR`）          |
| `/data/log`             | noVNC / CDP / Chrome 日志（可用 `LOG_DIR` 改）               |
| `/data/ssh`             | SSH 主机密钥 + 可选 `authorized_keys`（换容器后 IDE 少告警） |
| `/data/npm`             | npm cache（`npm_config_cache`）                              |
| `/data/npm-global`      | 全局 npm 包（`npm_config_prefix`）                           |
| `/data/.playwright-cli` | `@playwright/mcp` 产物（`PLAYWRIGHT_MCP_OUTPUT_DIR`）        |

```bash
# Docker 命名卷（推荐）
-v agent-sandbox-data:/data

# 或绑到宿主机目录
-v "$PWD/data:/data"
```

工作目录 `/home/workspace` 不在 `/data` 内；要一并保留请另挂 `-v ...:/home/workspace`。

## SSH（外部 IDE）

构建安装 `openssh-server`；入口执行 `sh /tmp/install-ssh.sh start`。用户 `root`，工作区建议打开 `/home/workspace`。

密码示例见上方 `docker run`。公钥可二选一：

```bash
# 环境变量（启动时写入 /root/.ssh/authorized_keys）
-e SSH_AUTHORIZED_KEYS="$(cat ~/.ssh/id_ed25519.pub)"

# 或持久化到卷
# 把公钥放到宿主机 data/ssh/authorized_keys 后挂 -v ...:/data
```

本机 `~/.ssh/config` 示例（Cursor / VS Code Remote SSH 可直接用）：

```sshconfig
Host agent-sandbox
  HostName 127.0.0.1
  Port 2222
  User root
  # IdentityFile ~/.ssh/id_ed25519
  StrictHostKeyChecking accept-new
```

```bash
ssh agent-sandbox
# 或
ssh -p 2222 root@127.0.0.1
```

日志：`$LOG_DIR/ssh/sshd.log`。主机密钥在 `/data/ssh/ssh_host_*`，与 `/data` 卷一起保留可减少换容器后的指纹提示。

## 默认书签

下游镜像可 `COPY`，或启动时挂载：

```bash
-v "$PWD/Bookmarks:/usr/local/share/google-chrome-cdp/Default/Bookmarks:ro"
```

要重新应用默认书签：清空 `/data/google-chrome`。

`Bookmarks` 为 Chrome 原生 JSON。示例：

```json
{
  "roots": {
    "bookmark_bar": {
      "children": [
        {
          "name": "示例站点",
          "type": "url",
          "url": "https://example.com"
        },
        {
          "name": "文档",
          "type": "folder",
          "children": [
            {
              "name": "MDN",
              "type": "url",
              "url": "https://developer.mozilla.org"
            }
          ]
        }
      ],
      "name": "书签栏",
      "type": "folder"
    },
    "other": {
      "children": [],
      "name": "其他书签",
      "type": "folder"
    },
    "synced": {
      "children": [],
      "name": "移动设备书签",
      "type": "folder"
    }
  },
  "version": 1
}
```

## 本地构建

```bash
git clone https://github.com/agent-components/agent-sandbox.git
cd agent-sandbox

# 若尚无依赖包，先预取到 vendor/（不进 git）：
./scripts/download-chrome-dep.sh
./scripts/download-node-dep.sh

docker build --platform linux/amd64 -t local/agent-sandbox:0.0.4 .
```

运行方式与公开镜像相同，把镜像名换成 `local/agent-sandbox:0.0.4` 即可。

## 仓库目录

| 路径                                        | 用途                                                    |
| ------------------------------------------- | ------------------------------------------------------- |
| `docker/root/`                              | → 容器 `/root/`（root 家目录）                          |
| `docker/home/entrypoint.sh`                 | → `/home/entrypoint.sh`（SSH + VNC；Chrome 按需或自启） |
| `docker/home/start/`                        | → `/home/start/`                                        |
| `docker/root/.local/bin/start_vnc.sh`       | VNC / noVNC / dock                                      |
| `docker/usr/local/share/google-chrome-cdp/` | CDP profile 种子（`Preferences`、可选 `Bookmarks`）     |
| `docker/tmp/install-ssh.sh`                 | 配置 / 启停 sshd（IDE Remote SSH）                      |
| `docker/tmp/`                               | 构建安装脚本（Node / 桌面 / Chrome / SSH）              |
| `vendor/`                                   | 预取的 Chrome / Node 包；构建时 bind，不进镜像层        |
| `scripts/download-chrome-dep.sh`            | 下载 Chrome `.deb`                                      |
| `scripts/download-node-dep.sh`              | 下载 Node linux-x64                                     |
| `Dockerfile`                                | 镜像构建                                                |
| `AGENTS.md`                                 | 给 AI 的容器能力说明                                    |
