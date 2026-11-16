# Mist Architect（岚·建筑设计）官网项目完整交接手册

最后更新：2026-11-16

本文档用于将此前由 Codex 推进开发的 **Mist Architect / 岚·建筑设计双语作品集官网** 完整移交给岚·建筑设计团队接手人及其 AI 编程助手（如 Claude Code、Cursor、Codex、Gemini 等）。文档涵盖了 AI 接手所需的全部上下文：**服务器 SSH 接入、阿里云架构拓扑、CI/CD 发布流、仓库文档索引、核心代码边界与线下凭证交接清单**。

> **安全红线声明**：根据仓库 [`AGENTS.md`](../AGENTS.md) 规范，任何 Git 跟踪文档严禁包含 SSH 私钥全文、GitHub Token、阿里云 AK/SK、搜索引擎推送密钥或预览环境 Basic Auth 明文密码。涉及敏感凭证的部分请按本文档「第 6 节：线下敏感凭证移交清单」通过加密渠道单独传递。

---

## 1. 给接手人 AI 助手的「开箱启动指令」

接手人将仓库克隆到本地并用 AI 编程工具打开后，可直接发送以下提示词让 AI 完成上下文加载：

```text
请先按顺序完整阅读以下文件，接手 Mist Architect 官网项目：
1. AGENTS.md（开发红线、分支模型与本地验证命令）
2. docs/PROJECT_HANDOVER_CN.md（SSH 接入、阿里云 ECS/OSS 架构与近期运维状态）
3. docs/AGENT_HANDOFF.md 与 docs/RELEASE_WORKFLOW.md（Local -> Preview -> Production 标准发布流）
4. CONTEXT.md 与 DESIGN.md（文案/SEO 语义约定与“留白与结构”视觉交互规范）

阅读完成后，请汇报当前分支状态、线上版本基线与操作红线，未经确认不要直接推送分支或修改线上生产环境。
```

---

## 2. 服务器 SSH 连接与密钥接入指南

### 2.1 服务器基础连接参数

| 配置项 | 值 / 说明 |
| :--- | :--- |
| **云厂商与地域** | 阿里云 ECS（华南 1 · 深圳 `cn-shenzhen`） |
| **公网 IP** | `47.106.120.253` |
| **操作系统** | Ubuntu 22.04 LTS |
| **日常部署用户** | `deploy`（运行 Node/PM2 与存放 `/srv/mist-architect` 发布目录） |
| **SSH 端口** | `22` |
| **本地默认私钥路径约定** | `~/.ssh/mist_aliyun_ed25519`（仓库发布文档统一引用该路径） |
| **系统级维护权限** | 修改 Nginx（`/etc/nginx`）或续期证书（`certbot`）需 `sudo` 权限或 `root` 登录 |

### 2.2 接手人配置 SSH 权限的两种方式

#### 方式 A：接手人生成独立 SSH 密钥并追加授权（推荐）

1. 接手人在本机终端生成专用 Ed25519 密钥对：
   ```bash
   ssh-keygen -t ed25519 -C "mist-arch-admin" -f "$HOME/.ssh/mist_aliyun_ed25519"
   chmod 600 "$HOME/.ssh/mist_aliyun_ed25519"
   ```
2. 查看公钥内容并发给当前交接人：
   ```bash
   cat "$HOME/.ssh/mist_aliyun_ed25519.pub"
   ```
3. 由当前管理员登录 ECS，将公钥追加至 `/home/deploy/.ssh/authorized_keys`（权限保持 `~/.ssh` 为 `700`，`authorized_keys` 为 `600`）。
4. **交接收尾（可选但建议）**：确认接手人 SSH 登录正常后，可清理旧开发机不再使用的公钥；若替换了用于自动部署的密钥对，需同步更新 GitHub Actions Secret `ALIYUN_ECS_SSH_KEY`（见 3.4 节）。

#### 方式 B：线下加密移交现有部署私钥

1. 通过加密渠道（如 1Password 共享、加密压缩包或当面 AirDrop，切勿通过代码仓库传递）获取现有私钥文件。
2. 保存至本机 `~/.ssh/mist_aliyun_ed25519` 并严格收紧文件权限（否则 SSH 会因权限过宽拒绝使用）：
   ```bash
   mkdir -p "$HOME/.ssh"
   chmod 700 "$HOME/.ssh"
   chmod 600 "$HOME/.ssh/mist_aliyun_ed25519"
   ```

### 2.3 推荐本机 `~/.ssh/config` 配置

在接手人电脑的 `~/.ssh/config` 中加入以下配置后，本人及 AI 助手即可直接用 `ssh mist-ecs` 连接：

```sshconfig
Host mist-ecs
  HostName 47.106.120.253
  User deploy
  Port 22
  IdentityFile ~/.ssh/mist_aliyun_ed25519
  IdentitiesOnly yes
```

### 2.4 SSH 连通性与线上健康度一键巡检命令

配置完成后，可运行以下命令（或让 AI 运行）验证连接及当前 ECS 运行状态：

```bash
ssh -i "$HOME/.ssh/mist_aliyun_ed25519" -o IdentitiesOnly=yes deploy@47.106.120.253 '
  set -euo pipefail
  echo "=== Release Pointers ==="
  echo -n "Preview:    " && cat /srv/mist-architect/shared/current-preview-release.txt
  echo -n "Production: " && cat /srv/mist-architect/shared/current-production-release.txt
  echo "=== PM2 Status ==="
  export NVM_DIR="$HOME/.nvm"
  . "$NVM_DIR/nvm.sh"
  node -v
  pm2 status --no-color
'
```

---

## 3. 阿里云端完整架构与运行时说明

### 3.1 架构拓扑总览

```text
[开发者本地 / AI Agent]
   │  (npm run typecheck && lint && test:e2e)
   ▼
[GitHub: MistArchitect/MistArchitectWeb]
   ├─ main 分支  ────────────────────────► GitHub Actions: CI (构建 + Playwright 冒烟测试)
   └─ preview/home-featured-projects 分支 ─► GitHub Actions: Deploy Preview
                                                 │  (构建 Next.js standalone + rsync over SSH)
                                                 ▼
                           [阿里云 ECS: 47.106.120.253 (cn-shenzhen)]
                              ├─ Nginx (:80 / :443, Let's Encrypt SSL)
                              │    ├─ preview.mist-arch.com (Basic Auth + noindex) ──► 127.0.0.1:3001 (PM2: mist-preview)
                              │    └─ mist-arch.com / www (公开生产，/ -> /zh 308) ──► 127.0.0.1:3002 (PM2: mist-production)
                              │         ▲
                              │         └── 预览确认通过后，人工 SSH 切换软链晋升至生产
                              ▼
[浏览器访问端] ── 图片直连请求 ──► [阿里云 OSS: mist-architects-media (cn-shenzhen)]
                                    └─ ?x-oss-process 动态裁切缩放并输出 AVIF / WebP / JPG
                                    └─ 开启 Referer 防盗链白名单 + 版本控制
```

### 3.2 ECS 服务器目录、进程与网络边界

* **Node 运行时**：位于 `deploy` 用户的 `nvm` 环境（`Node v24.14.1`），在非交互式 SSH 脚本中调用 `node` 或 `pm2` 前**必须先加载 nvm**：
  ```bash
  export NVM_DIR="$HOME/.nvm"
  . "$NVM_DIR/nvm.sh"
  ```
* **部署目录结构（`/srv/mist-architect/`）**：
  * `releases/<YYYYMMDDHHMMSS>-<short-sha>/`：按时间戳与 Git 短哈希命名的独立版本包（含 `.next/standalone`、`server.js`、`.next/static`）。
  * `shared/public/`：共享静态资源目录（包含约 76 MB 的 `HarmonyOS Sans` 字体及搜索引擎验证文件、微信二维码 `20260531-191007.jpeg`、`llms.txt`）。每次预览部署仅增量同步此目录并软链进具体 release，避免重复全量上传大字体包。
  * `shared/current-preview-release.txt` / `shared/current-production-release.txt`：记录当前预览与生产指向的 Release ID（当前均为 `20260707173800-02b2c99`）。
  * `current-preview` -> 指向当前预览版本的软链接（PM2 进程 `mist-preview`，监听 `127.0.0.1:3001`）。
  * `current-production` -> 指向当前生产版本的软链接（PM2 进程 `mist-production`，监听 `127.0.0.1:3002`）。
* **安全组与防火墙红线**：
  * 公网仅开放 `80/tcp`、`443/tcp`（以及用于运维的 `22/tcp`）。
  * **严禁重新开放 `8080/tcp`**（早期无域名阶段的临时预览端口，现已关闭，所有预览统一走受 Basic Auth 保护的 `https://preview.mist-arch.com`）。
  * `3001` 与 `3002` 仅绑定 `127.0.0.1`，绝不直接暴露公网。

### 3.3 域名、Nginx 与 HTTPS 证书（含 2026-10-31 关键避坑记录）

* **正式生产主域名**：`https://mist-arch.com`（`www.mist-arch.com` 301 重定向至主域名；访问根路径 `/` 会由 Next.js 返回 `308 Permanent Redirect` 跳转至 `/zh`）。
* **受保护预览域名**：`https://preview.mist-arch.com`（配置了 Nginx Basic Auth 认证及 `X-Robots-Tag: noindex` 响应头，防止搜索引擎和 AI 爬虫抓取未定稿内容）。
* **HTTPS 证书续期关键注意事项（必读）**：
  * 证书由 Certbot 管理（证书名：`mist-arch.com`，自动续期定时器已启用，续期钩子 `systemctl reload nginx`，当前新证书有效期至 **2027-01-29**）。
  * **2026-10-31 故障根因与红线**：证书目前仅包含 `mist-arch.com`、`www.mist-arch.com`、`preview.mist-arch.com` 三个域名。此前曾把未在阿里云完成 ICP 备案接入的四个别名域名（`mist.archi`、`www.mist.archi`、`hilarchitects.com`、`www.hilarchitects.com`）绑在同一张证书上；由于阿里云管局拦截未备案域名的 80/443 流量（返回 `403 Non-compliance ICP Filing`），导致 Let's Encrypt 的 HTTP-01 验证每次都失败，进而拖累主站证书在 2026-10-06 过期。
  * **铁律**：除非上述四个别名域名已完成阿里云 ICP 备案接入，或迁移至中国大陆境外主机做跳转，否则**绝不要把它们重新加回 `mist-arch.com` 的 Certbot 证书中**。证书配置备份位于 ECS 的 `/root/letsencrypt-backup-20261031203100.tgz`，可用 `sudo certbot certificates` 与 `sudo certbot renew --dry-run` 检查健康状态。

### 3.4 阿里云 OSS 媒体存储与预留 CDN 护栏

* **Bucket 信息**：`mist-architects-media`（地域 `cn-shenzhen`，公共读 `public-read`，已开启**版本控制**）。
* **当前公网访问源站**：`https://mist-architects-media.oss-cn-shenzhen.aliyuncs.com`
* **防盗链（Referer 白名单）**：
  * 已开启 Referer 白名单且禁止空 Referer（`AllowEmptyReferer=false`），直接在浏览器地址栏裸开 OSS 图片链接返回 `403` 属预期安全行为。
  * 允许的 Referer 包括生产域名、预览域名以及本地开发 `http://localhost:3000` / `http://127.0.0.1:3000`。
  * 若本地开发使用了其他端口（如 `3001`、`3100`），代码中的 `mediaUrl()` 在 `NODE_ENV=development` 下会自动走本地 `/api/media` 代理路由附带合法 Referer 拉取图片。
* **响应式图片处理管线**：
  * 组件统一使用 `src/components/oss-picture.tsx`（`<OssPicture>`）与 `src/lib/media.ts`，通过 OSS IMG 参数自动生成 AVIF、WebP 与 JPG 兜底 `<picture>`。
  * 注意 OSS 的 AVIF 单图总像素上限（约 943 万像素），`src/lib/media.ts` 已设置 `AVIF_MAX_WIDTH = 2560` 自动规避报错，大于 2560w 的档位自动回退到 WebP。
* **预留 CDN 域名护栏（`https://media.mist-arch.com`）**：
  * 当前阿里云账号尚未开通 CDN 服务（CLI 返回 `CdnServiceNotFound`），因此环境变量 `NEXT_PUBLIC_MEDIA_BASE` **必须保持未设置状态**。
  * 未来若需启用 CDN，必须**在同一个预览发布周期内同时完成**以下 4 步，缺一不可：开通阿里云 CDN -> 绑定 `media.mist-arch.com` 并配置 HTTPS 证书与 DNS CNAME -> 在 `next.config.ts` 的 `images.remotePatterns` 中加入 `media.mist-arch.com` -> 设置 `NEXT_PUBLIC_MEDIA_BASE=https://media.mist-arch.com` 并在 Preview 验证通过后再晋升生产。

### 3.5 GitHub 分支模型、CI/CD 与 Secrets 清单

* **GitHub 仓库**：`https://github.com/MistArchitect/MistArchitectWeb.git`
* **持久分支规范**：
  * `main`：默认分支，代表最新已获批的权威源码；Push 或 PR 会触发 `.github/workflows/ci.yml`（运行 `typecheck`、`lint`、`build`、Playwright 端到端冒烟测试）。
  * `preview/home-featured-projects`：预览自动部署分支；Push 后自动触发 `.github/workflows/deploy-preview.yml`，完成构建并部署至 `https://preview.mist-arch.com`。
  * *注*：GitHub 远端目前还留有 3 个早期历史临时分支（`origin/codex/issue-2-about-snippet`、`origin/codex/issue-2-bing-seo-metadata`、`origin/codex/issue-4-readme-about`）。接手后确认无需保留即可按分支卫生规范清理删除。
* **GitHub Actions 必需的 6 个 Repository Secrets**：
  * `ALIYUN_ECS_HOST`：`47.106.120.253`
  * `ALIYUN_ECS_USER`：`deploy`
  * `ALIYUN_ECS_PORT`：`22`
  * `ALIYUN_ECS_SSH_KEY`：`deploy` 用户的完整 OpenSSH 私钥文本（含 `-----BEGIN OPENSSH PRIVATE KEY-----` 首尾行与换行，严禁填 `.pub` 公钥；可通过 `gh secret set ALIYUN_ECS_SSH_KEY --repo MistArchitect/MistArchitectWeb < ~/.ssh/mist_aliyun_ed25519` 重置）
  * `PREVIEW_AUTH_USER`：预览站 Basic Auth 用户名
  * `PREVIEW_AUTH_PASSWORD`：预览站 Basic Auth 密码
* **标准上线与回滚流程**：
  1. 本地开发并跑通全套校验：`npm run typecheck && npm run lint && npm run build && npm run test:e2e && git diff --check`
  2. 提交至 `main`，并将 `preview/home-featured-projects` 指向同一已审阅 commit 推送，等待 `Deploy Preview` 工作流成功（如需手动重跑最新分支代码，请在 GitHub Actions 选择 **Run workflow**，切勿对旧记录点 **Re-run all jobs**）。
  3. 在 `https://preview.mist-arch.com` 审阅无误后，按 [`docs/RELEASE_WORKFLOW.md`](./RELEASE_WORKFLOW.md) 第 3 节命令 SSH 登录 ECS，将 `current-production` 软链指向 `current-preview-release.txt` 中的 Release ID 并重启 `mist-production`。如需紧急回滚，只需将 `current-production` 指回 `/srv/mist-architect/releases/` 下的上一个目录并重启 `mist-production` 即可秒级恢复。
  4. 每次晋升生产后，务必同步更新 [`AGENTS.md`](../AGENTS.md)、[`docs/AGENT_HANDOFF.md`](./AGENT_HANDOFF.md)、[`docs/RELEASE_WORKFLOW.md`](./RELEASE_WORKFLOW.md)、[`docs/CICD.md`](./CICD.md) 中的 Release ID，并在 [`docs/DEVELOPMENT_LOG.md`](./DEVELOPMENT_LOG.md) 追加记录。

---

## 4. 仓库文档全景导航（AI 按需查阅索引）

仓库采用高度文档化的交接结构，AI 在执行特定任务前应查阅对应专题文档：

| 文档路径 | 核心职责与 AI 查阅时机 |
| :--- | :--- |
| [`AGENTS.md`](../AGENTS.md) | **AI 唯一入口规范**：阅读顺序、分支模型、操作红线（Hard Rules）与本地必跑校验命令 |
| [`CONTEXT.md`](../CONTEXT.md) | **领域术语与文案边界**：明确 Search Result Snippet、Meta Description 与页面首段可见文案的边界及中英文对齐规则 |
| [`DESIGN.md`](../DESIGN.md) | **视觉与交互蓝图（Void & Structure）**：黑白灰无强调色体系、字号层级、全屏 Sticky Hero / Scroll Overlay 覆盖式转场、项目详情页信息架构 |
| [`README.md`](../README.md) | **工程速览**：技术栈（无 CMS、无 Tailwind 运行时依赖、纯手写 CSS 变量 + Motion + GSAP/Lenis）、路由表与本地启动命令 |
| [`docs/PROJECT_HANDOVER_CN.md`](./PROJECT_HANDOVER_CN.md) | **本中文总交接手册**：SSH 接入、云端拓扑、证书/OSS 避坑指南与线下凭证核对表 |
| [`docs/AGENT_HANDOFF.md`](./AGENT_HANDOFF.md) | **英文技术状态基线**：当前路由状态、ECS/PM2 状态、媒体覆盖范围与已知待办事项 |
| [`docs/RELEASE_WORKFLOW.md`](./RELEASE_WORKFLOW.md) | **发布操作手册**：从本地验证、推送预览到 SSH 晋升生产的完整分步脚本 |
| [`docs/CICD.md`](./CICD.md) | **GitHub Actions 详解**：`ci.yml` 与 `deploy-preview.yml` 执行细节、Secrets 要求、HTTPS 证书域名变更说明 |
| [`docs/IMAGE_PIPELINE.md`](./IMAGE_PIPELINE.md) | **OSS 图片管线规范**：Bucket 目录约定、文件名编码规则、质量档位、响应式预设与新增图片步骤 |
| [`docs/SEO.md`](./SEO.md) | **搜索引擎优化手册**：`src/lib/seo.ts` 元数据模型、JSON-LD 结构化数据、Bing/百度验证文件、IndexNow 提交脚本 |
| [`docs/GEO_PLAN.md`](./GEO_PLAN.md) | **AI 搜索可见性（GEO）计划**：`public/llms.txt` 维护规则、AI 爬虫策略（`OAI-SearchBot` / `GPTBot`）与品牌引用监测词 |
| [`docs/GSAP_ANIMATIONS.md`](./GSAP_ANIMATIONS.md) | **动效模式参考**：`@gsap/react` + ScrollTrigger + Lenis 平滑滚动与克制型建筑视觉动效范式 |
| [`docs/DEPLOYMENT_PLAN.md`](./DEPLOYMENT_PLAN.md) | **早期阿里云选型与扩容规划**：ECS 规格演进建议（2C2G -> 2C4G -> 4C8G）与环境拆分预案 |
| [`docs/About.md`](./About.md) | **关于页原始文案底稿**：事务所简介、两位合伙人（李博、程博）履历、奖项与出版展览记录 |
| [`docs/DEVELOPMENT_LOG.md`](./DEVELOPMENT_LOG.md) | **完整时间线开发日志**：自 2026-04 立项以来每一次功能迭代、线上排障与版本号变更记录 |

---

## 5. 代码核心入口与当前业务待办事项

### 5.1 核心代码目录速查

* **全站中英文内容数据源**：[`src/content/site.ts`](../src/content/site.ts)（项目已移除早期实验性的 Sanity CMS，所有页面文案、项目列表、Hero 轮播图、About 信息均在此文件中以类型安全结构维护）。
* **内容读取适配层**：[`src/lib/content.ts`](../src/lib/content.ts)。
* **OSS 媒体 URL 与响应式图片组件**：[`src/lib/media.ts`](../src/lib/media.ts)、[`src/components/oss-picture.tsx`](../src/components/oss-picture.tsx)、[`src/app/api/media/route.ts`](../src/app/api/media/route.ts)（仅本地开发代理）。
* **SEO / JSON-LD / Sitemap / Robots**：[`src/lib/seo.ts`](../src/lib/seo.ts)、[`src/app/sitemap.ts`](../src/app/sitemap.ts)、[`src/app/robots.ts`](../src/app/robots.ts)、[`public/llms.txt`](../public/llms.txt)。
* **全局样式系统**：[`src/app/globals.css`](../src/app/globals.css)。
* **自动化冒烟测试**：[`tests/e2e/home.spec.ts`](../tests/e2e/home.spec.ts)（若本地 `3000` 端口被其他项目占用，可通过 `PLAYWRIGHT_PORT=3100 npm run test:e2e` 指定端口运行）。

### 5.2 AI 必须遵守的内容边界与后续待办（Open Tasks）

1. **切勿虚构未完成项目的详情内容**：目前全站仅有 **`field-academy`（苏州钟家荡原野学社 / WILD WORKSHOP）** 具备完整的多章节图文与平面图纸详情；其余项目（如青年实验剧场、万致天地自然博物园、拓竹首店等）故意展示“全屏封面 + 内容整理中提示 + 返回项目索引链接”的兜底页。在业主提供真实图文与图纸并上传至 OSS `projects/<slug>/` 前，**严禁 AI 自动编造项目段落或参数**。
2. **切勿编造 ICP 备案号**：页脚已预留 `NEXT_PUBLIC_ICP_LICENSE` 渲染逻辑，在主域名正式拿到真实备案号前必须留空，不得填入占位符或猜测值。
3. **Journal（日志）配图迁移**：目前 `/zh/journal` 与 `/en/journal` 仍使用 Unsplash 占位图，待正式工作室/项目日志图片准备好后可上传至 OSS 并替换。
4. **AI 训练爬虫策略待决策**：当前默认允许 `OAI-SearchBot` 抓取公开生产页以支持 ChatGPT 搜索引用；是否限制 `GPTBot` / `Google-Extended` 用于模型训练待事务所负责人拍板（见 [`docs/GEO_PLAN.md`](./GEO_PLAN.md)）。
5. **按需开通 `media.mist-arch.com` CDN**：待阿里云账户开通 CDN 服务后按 3.4 节四步护栏一次性切换。

---

## 6. 线下敏感凭证与平台权限移交核对表

以下权限与密钥**不存放在代码仓库中**，交接双方请逐项核对移交：

- [ ] **GitHub 组织与仓库权限**：将接手人 GitHub 账号 `guli-guli` 设为 `MistArchitect` 组织的 **Owner**（及 `MistArchitect/MistArchitectWeb` 仓库 **Admin**），以便完整管理仓库、Secrets 与 GitHub Actions。
- [ ] **ECS 服务器 SSH 权限**：按本文第 2.2 节将接手人的 SSH 公钥写入 `deploy@47.106.120.253`（以及 `root` 或具备 `sudo` 权限的运维账号，以便执行 Nginx / Certbot 维护）。
- [ ] **阿里云控制台权限**：移交阿里云主账号，或为接手人开通包含 **ECS（深圳）**、**OSS（`mist-architects-media`）**、**云解析 DNS（`mist-arch.com` 等域名）** 及后续 **CDN** 管理权限的 RAM 管理员账号及 `aliyun` CLI 配置信息。
- [ ] **预览站访问凭证**：移交 `https://preview.mist-arch.com` 的 Nginx Basic Auth 用户名与密码（对应 ECS 上的 htpasswd 文件及 GitHub Secrets 中的 `PREVIEW_AUTH_USER` / `PREVIEW_AUTH_PASSWORD`）。
- [ ] **搜索引擎站长平台权限**：
  - Bing Webmaster Tools（已验证 `https://mist-arch.com`，可查看收录、URL Inspection 与 AI Performance）
  - 百度搜索资源平台（已验证 `baidu_verify_codeva-rzwTLycS3q.html` 及主动推送 API Token）
  - Google Search Console（如已绑定）
