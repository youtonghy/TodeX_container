# TodeX Agent 容器

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a></p>

这是一个 Docker 镜像，内置 `todex-agentd`（[TodeX 后端](https://github.com/youtonghy/TodeX_backend)）和 Agent CLI，可以直接与 TodeX Desktop 配对。Agent 在容器里运行，只能访问你挂载进去的宿主机目录，碰不到机器上的其他东西。

镜像预装 Codex、OpenCode、Pi。它们都是开源许可，每个镜像版本固定。Claude Code 的许可不允许放进公开镜像，所以在首次启动时装进容器的 home 卷。其他 TodeX Provider（Grok Build、Devin、Antigravity、DeepSeek Harness、omp）也可以这样安装，或者在 Desktop 的 CLI 管理页里安装。omp（oh-my-pi）是体积较大的 Bun 编译二进制，不是 npm CLI，所以不预装：需要时用 `--agents claude-code,omp`（`TODEX_EXTRA_AGENTS`）安装。

## 亮点

- **隔离运行**：Agent 在容器里运行，只能看到你挂载的文件夹；你的密钥、其他项目和机器上的其他内容都碰不到。
- **一条命令就绪**：`todexc up` 启动后端，预装 Codex、OpenCode 和 Pi，Claude Code 在首次启动时安装。
- **内外路径一致**：挂载的文件夹保持宿主机路径（Windows 上使用声明的映射），工作区、git worktree 和 TodeX 中的“打开”都能对上。
- **沿用你的配置**：在 TodeX 桌面端里对容器发起对话时，会自动安装该对话所用的 Agent（如缺失），并从已有后端复制它的账号、设置、MCP 服务器和 Skill。
- **在 TodeX 桌面端中管理**：无需终端即可创建、升级、重新挂载、冻结和清理容器。
- **默认安全**：只接受已配对设备，传输加密，默认只发布在本机回环地址，容器内不挂载 Docker socket。

## 快速开始（Linux、macOS）

```sh
curl -fsSLO https://raw.githubusercontent.com/youtonghy/TodeX_container/main/bin/todexc
chmod +x todexc
./todexc up --mount ~/projects
```

`todexc` 需要 Docker 和 Compose v2。容器以你的用户 ID 运行，后端发布在 `127.0.0.1:7345`，`~/projects` 在容器里也挂在同一路径。

接下来在 TodeX Desktop 里操作：

1. **配对。** 设置 → 后端连接 → 添加，填 `http://127.0.0.1:7345`，开始配对，Desktop 会显示验证码。在宿主机运行 `./todexc pair`，输入这个验证码，Desktop 随即连上。
2. **带上 Agent 配置。** 不需要预先复制。只要 Desktop 同时连着你原有的 TodeX 后端，在容器里发出某个对话的第一条消息时，会先在容器缺少时安装该对话的 Agent，再复制这个 Agent 的 Provider 账号（API Key、Base URL）、CLI 设置和指令、MCP 服务器、技能，让 Agent 以相同配置在容器里运行。容器上已有的内容不会被删除，你在容器里改过的条目保持不变。SSH 主机不会复制，因为容器里没有你的私钥。想一次性全部复制，可以在后端页面使用“同步 Agent 配置”（设置 → 后端连接 → 配置同步）；自动复制可在 设置 → TodeX Container 中关闭。

   ![TodeX 桌面端中的配置同步](docs/screenshots/config-sync-zh.png)

3. **开始工作。** 新建工作区，用“本地选择”选 `~/projects` 下的目录。容器内外路径相同，所以 Agent 输出的路径、git worktree、Desktop 里的“打开”都对得上。

订阅登录（Codex 用 ChatGPT 账号、Claude Code 用 Claude 账号）可能需要在容器里登录一次：在 Desktop 中打开这个后端的终端，运行 `codex login --device-auth`，或者运行 `claude` 后输入 `/login`。登录状态保存在 home 卷里。

## 在 TodeX Desktop 中管理

不用 `todexc`，TodeX Desktop 也能完成上面这些（设置 → **TodeX Container**）：检测 Docker 环境，创建、启动、停止、升级、修改挂载、删除容器，查看日志，并自动清理旧镜像和长时间停止的容器。在 Desktop 的“新建工作区”里选 **容器工作区**，会把所选目录挂载进容器（需要时新建容器）、自动配对并连接、创建工作区并运行初始化指令；Agent 和它的配置会在第一次对话时按上面的方式带进容器。Desktop 把每个实例保存在与 `todexc` 相同的 `~/.config/todex-container/<名称>/` 文件里，两者管理的是同一批容器。在 Linux 上，Desktop 新建的容器不往宿主机发布端口，只通过本地 socket 连接；其他平台上，Desktop 从设置里的端口范围（默认 17345–17444）随机挑一个空闲端口发布，并且不会用本机后端的端口。Desktop 还能在新建容器工作区时运行初始化指令（例如 `pnpm install`），并把空闲的容器用 `docker pause` 冻结，再次对话时自动恢复。


容器里的 Agent CLI 会显示在 Desktop 的 CLI 管理页中；随镜像提供的 CLI 标记为“随镜像更新”。

![TodeX 桌面端中的 CLI 管理](docs/screenshots/settings-cli-zh.png)
## 本地 socket（Linux）

在 Linux 上，`todexc` 还会把 `~/.config/todex-container/<name>/ipc/`（以 `0700` 创建，属于你）挂到容器的 `/run/todex-ipc`，后端在里面创建本地 socket `agentd.sock`。同一台机器上的 TodeX Desktop 通过这个 socket 发现容器，并自己批准配对请求，不需要输入验证码。`todexc up` 和 `todexc status` 会打印 socket 路径。其他机器和客户端照旧使用上面的 URL 加验证码流程。

`todexc up --no-publish` 完全不发布宿主机端口，容器就不会占用其他后端需要的端口，这时只有本机的 Desktop 能连接。`--publish` 重新打开端口。

socket 只接受与后端运行用户相同 UID 的连接，`todexc` 会把这个 UID 设成你的。经它配对不需要网络侧的批准入口，信任程度等同于对后端数据目录的文件访问权限。

- macOS 和 Windows：Docker Desktop 无法把容器里的 Unix socket 传到宿主机，所以 `todexc` 在这些系统上不挂载它。Desktop 走 TCP 连接，配对用 `todexc pair`（或 `docker exec … todex-agentd pair approve`）批准。
- rootless Docker、Podman 和 `userns-remap`：容器里的 UID 与宿主用户的 UID 不同，socket 会拒绝你的连接，Desktop 回退到 TCP。

## `todexc`

| 命令 | 作用 |
| --- | --- |
| `todexc up [--mount PATH[:TARGET]]... [--port N] [--listen ADDR] [--no-publish] [--agents LIST] [--ssh-agent] [--tag TAG]` | 创建或更新实例并启动；选项会被记住 |
| `todexc pair [CODE]` | 批准 Desktop 的配对请求；暂时没有请求时会等待 |
| `todexc devices [revoke ID]` | 列出已配对设备，或撤销其中一个 |
| `todexc mount list\|add PATH[:TARGET]\|rm PATH` | 修改挂载目录；容器会重建，home 卷保留 |
| `todexc upgrade` | 拉取新镜像并重建容器 |
| `todexc status`、`logs [-f]`、`shell`、`down` | 查看状态、以 `todex` 身份进入 shell、停止；`down` 保留 home 卷 |

在命令前加 `--name NAME` 可以同时运行多个实例，每个实例要用不同的 `--port`。实例配置保存在 `~/.config/todex-container/<name>/`。

- `--mount PATH` 按原路径挂载。`PATH:TARGET` 挂到别的路径。每个挂载都会作为宿主路径和容器路径的映射公布出去，Desktop 的“本地选择”和“打开”靠它换算路径。
- `--agents` 指定首次启动时安装的 CLI，默认 `claude-code`，传 `""` 表示不装。
- `--ssh-agent` 把宿主机的 SSH agent 转发进容器，Agent 就能用你的密钥 `git push`。默认关闭。
- `--listen 0.0.0.0` 允许其他机器连接。对方仍然需要配对，流量全程加密。

工作区 id 由路径计算。目录被用作工作区后又换了挂载路径，它的 id 会变，所以挂载路径尽量保持不变。

## Docker Compose

```sh
cp .env.example .env   # 设置 TODEX_WORKDIR、TODEX_PATH_MAPPINGS、TODEX_UID、TODEX_GID
mkdir -p -m 700 ~/.config/todex-container/default/ipc   # Linux：本地 socket 目录
docker compose up -d
docker compose exec -u todex todex todex-agentd pair approve <验证码>
```

`compose.yaml` 挂载一个目录，默认按原路径挂载，设置了 `TODEX_WORKDIR_TARGET` 时挂到该路径。要挂更多目录，就在 `compose.override.yaml` 里加 `volumes`，并把所有挂载目标用 `:` 连接，写进 `TODEX_AGENTD_WORKSPACE_ROOTS`。

本地 socket 出现在 `TODEX_IPC_DIR`（默认 `~/.config/todex-container/default/ipc`）里；容器带有标签 `io.todex.instance=${TODEX_INSTANCE:-default}`。首次启动前按上面的命令自己创建这个目录：目录不存在时，Docker 会以 root 身份创建它以及缺失的上级目录。entrypoint 之后会把目录本身交给 `TODEX_UID`，但 root 所有的上级目录不会变。macOS 和 Windows 上宿主机无法使用这个 socket（见[本地 socket](#本地-socketlinux)）。

### Windows 宿主机

Windows 路径无法按原路径挂载，所以要挂到 `/workspace` 下，并声明路径对应关系。在 `.env` 里写：

```sh
TODEX_WORKDIR=C:\Users\me\code
TODEX_WORKDIR_TARGET=/workspace/code
TODEX_PATH_MAPPINGS='[{"hostPath":"C:\\Users\\me\\code","backendPath":"/workspace/code"}]'
```

Desktop 会用这个映射，把“本地选择”选中的目录换成容器路径；“打开”时再换回宿主路径。

## 镜像内容

| 组件 | 位置 |
| --- | --- |
| `todex-agentd`（release 二进制，SHA-256 校验） | `/usr/local/bin/todex-agentd` |
| Node.js 24 LTS | `/opt/node` |
| Codex、OpenCode、Pi（版本见 `agents/package-lock.json`） | `/opt/todex/agents` |
| git、gh、ssh、ripgrep、jq、python3、curl | 系统包（Debian trixie） |

容器在 `tini` 下以非特权用户 `todex` 运行 `todex-agentd serve`。启动时，入口脚本依次完成三件事：把 `todex` 的 UID/GID 对齐到 `TODEX_UID`/`TODEX_GID`，安装 `TODEX_EXTRA_AGENTS` 中还没装的 CLI，然后降权。

需要长期保留的数据都在 `todex` 的 home 卷里：

- 后端数据目录 `~/.todex-agent`：配对密钥、已配对设备、Provider 配置、会话；
- 各 Agent 自己的配置和登录：`~/.codex`、`~/.claude`、`~/.config/opencode`、`~/.pi`、`~/.omp` 等；
- 之后安装的 CLI：`~/.local`。

更新靠换新镜像。后端的自更新已关闭；镜像自带的 CLI 在 Desktop 里显示“随镜像更新”。

## 安全说明

- 后端只接受已配对的设备，并强制加密传输；默认只发布在宿主机回环地址上。
- Agent 对挂载目录有完整的读写权限，也能访问网络。容器隔离的是宿主机的其余部分，挂载目录本身不受保护。
- Provider 的 API Key 以仅属主可读的文件存在 home 卷里，和直接装在宿主机上一样。备份这个卷时要把它当作机密处理。
- 不会挂载 Docker socket。

## 开发

```sh
# 用已发布的后端构建本地镜像
docker compose -f compose.yaml -f compose.build.yaml up -d --build

# 用 ../TodeX_backend 中尚未发布的后端构建
TODEX_AGENTD_SOURCE=source docker compose -f compose.yaml -f compose.build.yaml up -d --build

# 对镜像运行测试
tests/smoke.sh todex_container:local
tests/pairing-e2e/run.sh todex_container:local   # 需要 ../TodeX_protocol
tests/todexc.sh                                  # 只测启动器，不需要 Docker
```

版本固定在两个地方：`Dockerfile` 的构建参数（`TODEX_AGENTD_VERSION`、`NODE_VERSION`），以及 `agents/package.json` 和它的 lockfile。

`.github/workflows/checks.yml` 在每次 push 和 PR 时运行：先跑 shellcheck、hadolint 和 `tests/todexc.sh`（不需要 Docker 的启动器测试），再在原生 runner 上分别构建 `linux/amd64` 和 `linux/arm64`，并跑冒烟测试和配对测试。手动运行 *Publish image*（`image.yml`）会先重跑这些检查，然后推送 `ghcr.io/youtonghy/todex_container` 的 `:<后端版本>`、`:<后端版本>-<yyyymmdd>`，以及可选的 `:latest`。

镜像背后的设计，以及后端和客户端的接口，见 [docs/PLAN.md](docs/PLAN.md)；贡献规范见 [AGENTS.md](AGENTS.md)。
