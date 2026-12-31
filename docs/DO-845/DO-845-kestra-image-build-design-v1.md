# Kestra 2.1.3 自建 slim 镜像与 CI 构建线设计（DO-845）

## 1. 目标

在 fork `dolfly/kestra` 上建立一条「fork 发布线 + 自建 slim 镜像 + CI 构建」链路，
产出镜像 `ghcr.io/dolfly/kestra:2.1.3-dolfly.1`（包可见性说明见 §7），供父卡 DO-834 在 MYNAS 上用
compose 部署（部署本身归 KO/`rd_deploy`，不在本卡范围）。

## 2. 分支策略

| 分支 | 含义 | 上游来源 | 对齐 commit sha（截至 2026-12-31） |
| ---- | ---- | -------- | ----------------------------------- |
| `main` | 上游 `develop` 的完全镜像，只同步上游、永不提交 fork 自有改动 | `kestra-io/kestra` `develop` | `e3ab348097aaca25a01c00102d764933880e09c3` |
| `dev` | 集成分支（fix + release），版本 tag 与镜像都从 `dev` 出 | `kestra-io/kestra` `releases/v2.1.x` | `1191902d842a7deeaaaafcb83f4d58ebe4c63c11` |

要点：

- 上游默认分支是 `develop`（不是 `main`），同步映射为 **上游 `develop` → fork `main`**；
  因此 fork 的默认分支已设为 `main`。
- 生产钉 2.x（当前 v2.1.3），上游同时维护多条 backport 线，只跟 2.x 这条
  （`releases/v2.1.x`）。`dev` 从 `releases/v2.1.x` HEAD 切出，`gradle.properties`
  版本为 `2.1.3`（含 tag `v2.1.3` 之后两条 backport fix）。
- fork 继承的上游 `develop`、`releases/*` 等分支保持原样，仅作上游同步参照，不参与构建。
- fork 自有改动（CI、Dockerfile）只进 `dev`，走 PR；`main` 永不直推。

## 3. 镜像构建方案

采用上游同款 **slim** 形态：

- **基镜像**：`ghcr.io/kestra-io/kestra-base:latest-slim`（JRE 25 + uv，无插件、无 python），
  由上游 `global-push-base-image.yml` 每晚重建，`latest-slim` 与 `latest-jre25-slim` 为同一镜像。
- **应用产物**：复用上游 `Dockerfile`（已默认 `BASE_IMAGE=latest-slim`）与构建任务
  `./gradlew executableJar`，产出自执行 fat jar（`build/executable/kestra-2.1.3`），
  复制为 `docker/app/kestra`，由 `docker-entrypoint.sh` 以 `exec /app/kestra "$@"` 启动。
- **前端**：UI 通过 `npm ci && npm run build`（`vite build`）打进 jar。
- **插件**：**不打进镜像**（`plugins/` 目录留空）。slim 镜像运行时按需从 Maven 拉取插件。

构建命令链（CI 中执行）：

```text
npm ci && npm run build            # ui/
./gradlew executableJar --parallel # 全模块编译 + shadowJar
cp build/executable/* docker/app/kestra
mkdir -p plugins                   # slim：插件目录留空
docker build --build-arg BASE_IMAGE=ghcr.io/kestra-io/kestra-base:latest-slim .
```

产物：`ghcr.io/dolfly/kestra:2.1.3-dolfly.1`（linux/amd64，MYNAS 为 x86_64）。

## 4. CI 工作流（`.github/workflows/build-image.yml`）

| 触发 | 行为 |
| ---- | ---- |
| `push` 到 `dev` | 构建 + 冒烟测试 + 推 `ghcr.io/dolfly/kestra:2.1.3-dolfly.1` |
| `pull_request` 到 `dev` | 构建 + 冒烟测试（不推送，tag 用 `pr-<n>`） |
| `workflow_dispatch` | 构建 + 冒烟测试 + 推送（tag 可输入，默认 `2.1.3-dolfly.1`） |

冒烟测试：`docker run --rm <image> --version` 输出必须包含 `2.1.3`，
即自测「镜像版本输出为 2.1.3」这一条。

> **前置条件（仓库设置，非代码）**：fork 的 `Settings → Actions → General → Workflow
> permissions` 必须为 **Read and write permissions**（`default_workflow_permissions: write`）。
> 实测「read」档（读仓库内容与包）即使 workflow 显式声明 `permissions: packages: write`，
> `GITHUB_TOKEN` 推 GHCR 仍被 registry 拒（`denied`）；本卡已将该设置改为 write。

继承的上游 CI 处理：fork 复制了上游全部 workflow，其中 `pull-request.yml` 与
`security-scan.yml` 会在每个 PR 上触发，且依赖 `kestra-io` 的组织 secrets / DockerHub /
GCP WIF / Develocity 等 fork 不具备的设施，必然失败。本卡随 PR **移除这两个 workflow**，
fork 侧 PR 校验由 `build-image.yml` 的 `pull_request` 触发承担。

## 5. 插件按需拉取与预热方案（供 KO 部署时执行）

slim 镜像不打插件，首次执行会被插件下载拖住（实测两个插件可超 30s 未装完）。
部署侧（KO）须在首次执行前预热，方案二选一：

1. **kestractl**（上游官方工具，推荐）：
   ```bash
   kestractl plugins download 2.1.3 \
     --plugins-dir /root/projects/kestra/plugins \
     --plugins io.kestra.plugin:plugin-script-python,io.kestra.plugin:plugin-script-shell \
     --concurrency 50
   ```
   再把该目录挂到容器 `/app/plugins`。
2. **容器内 `kestra plugins install`**：启动后进入容器执行
   `kestra plugins install io.kestra.plugin:plugin-script-python`，落到 `/app/plugins`。

## 6. 验证与验收对照

- fork 存在、`main` = 上游 `develop` 镜像（对齐 sha 见 §2）、`dev` 为集成分支 —— 已设好。
- 镜像 `ghcr.io/dolfly/kestra:2.1.3-dolfly.1` 可查/可拉、版本输出 2.1.3 —— CI 冒烟测试 + 推送。
- CI 全绿 + mergeable；合并后 `git fetch` 确认进 `dev` —— PR 交付，由 TO 验证合并。

## 7. 风险与边界

- 首次全量构建较慢（`executableJar` 全模块 + UI vite build），依赖 `setup-gradle` /
  `setup-node` 的 GHA 缓存加速；`timeout-minutes: 90` 兜底。
- 不启用 Enterprise、不产生费用、不接真实凭据；镜像只进 `ghcr.io/dolfly/kestra`
  （dolfly 自有 GHCR 命名空间，不推公开 Docker Hub）。注意：fork 为公开仓库，GHCR 包
  可见性随仓库为 **public**（GitHub 不允许公开仓库的容器包设为私有）；若要真正
  「私有可见性」，需 GitHub Pro（公开仓库的私有 fork）或换用独立私有仓库承载镜像，
  属待 dolfly 决策项。
- 构建只在 linux/amd64；如需 arm64 后续再扩（当前无部署面）。
