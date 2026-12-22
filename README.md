# Lab Safety System

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1290575594.gif)![README views (estimated)](https://img.shields.io/github/downloads/LIghtJUNction/gh-readmeter/portfolio-readmeters/repo-1290575594.gif.svg?label=README+%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70&displayAssetName=false)
<!-- /readmeter:views -->

实验室信息管理系统，当前重点是实验室安全管理。主仓库是 Rust 后端项目，前端项目以 Git 子模块维护在 [`frontend/`](./frontend)。

- 后端仓库：`lab-safety-system`，提供认证授权、业务 API、文件上传、命令行用户管理和 PostgreSQL 数据访问。
- 前端子模块：`frontend/`，提供实验室安全管理界面。
- 前端仓库：<https://github.com/LIghtJUNction/lab-safety-system-frontend>
- 多平台部署与首次管理员登录教程：[`docs/deployment.md`](./docs/deployment.md)
- 后端功能与前端对接文档：[`docs/backend-api.md`](./docs/backend-api.md)
- 前后端开发与联调协作指南：[`docs/collaboration-guide.md`](./docs/collaboration-guide.md)

## 版本更新

- v0.2.2：升级 SQLx 至 0.9.1、移除未使用的 RSA 依赖，精简数据库驱动特性；CI 新增独立 PostgreSQL 18 服务，实际执行数据库集成测试。

## 功能范围

- 多实验室管理：实验室主数据、实验室成员关系、实验室内角色
- 实验室安全隐患管理：按实验室上报问题照片、责任认领、整改照片上传、整改提交和闭环统计
- 系统管理员、实验室管理员、实验室成员、访客登录后看到不同界面
- 法规条例、事故案例、培训考核、设备预约、报修工单、用户管理和统计分析
- 账号密码登录、Passkey、SSO 单点登录回调、OAuth 授权登录回调
- PostgreSQL 持久化存储
- 命令行用户管理：仅系统管理员可用

## 技术栈

- 后端：Rust + Axum
- 数据库：PostgreSQL
- 前端：React + Vite
- 部署：Docker / Docker Compose
- 镜像仓库：Docker Hub + GHCR

## 快速部署（零配置）

整合镜像：前端 + API 一个容器，PostgreSQL 另一个。**不需要手写 `.env`**，拉下来就能跑。首次启动会生成随机 `SECRET_KEY` 并保存在专用持久卷中；PostgreSQL 默认只在 Compose 内网开放。

### Windows（PowerShell + Docker Desktop）

```powershell
mkdir lab-safety-system; cd lab-safety-system
iwr https://raw.githubusercontent.com/LIghtJUNction/lab-safety-system/main/deploy-quickstart.ps1 -OutFile deploy-quickstart.ps1
powershell -ExecutionPolicy Bypass -File .\deploy-quickstart.ps1
```

打开 <http://localhost:8080>，用户名 `admin`，密码看终端里的 `Generated password`。

### Linux / macOS

```bash
mkdir -p lab-safety-system && cd lab-safety-system
curl -fsSLO https://raw.githubusercontent.com/LIghtJUNction/lab-safety-system/main/deploy-quickstart.sh
bash deploy-quickstart.sh
```

或只下一份 compose 后：

```bash
curl -fsSLO https://raw.githubusercontent.com/LIghtJUNction/lab-safety-system/main/docker-compose.integrated.yml
docker compose -f docker-compose.integrated.yml up -d
docker compose -f docker-compose.integrated.yml exec app \
  lab-safety-system users bootstrap-super-admin --generate-password true
```

### Arch Linux（AUR）

预编译发布版 [lab-safety-system-bin](https://aur.archlinux.org/packages/lab-safety-system-bin) 与开发版 [lab-safety-system-git](https://aur.archlinux.org/packages/lab-safety-system-git) 二选一：

```bash
paru -S lab-safety-system-bin
# 或跟随开发分支：paru -S lab-safety-system-git
sudo lab-safety-system-setup   # 配 PostgreSQL、写 env、启动服务、创建 admin
```

生产环境更细的反向代理、换密钥、Windows/NAS/ARM64 说明见 [`docs/deployment.md`](./docs/deployment.md)。

## 镜像地址

Docker Hub：

- 整合镜像：`docker.io/lightjunction/lab-safety-system:latest`
- 后端镜像：`docker.io/lightjunction/lab-safety-system-backend:latest`
- 前端镜像：`docker.io/lightjunction/lab-safety-system-frontend:latest`

GHCR：

- 整合镜像：`ghcr.io/lightjunction/lab-safety-system:latest`
- 后端镜像：`ghcr.io/lightjunction/lab-safety-system-backend:latest`
- 前端镜像：`ghcr.io/lightjunction/lab-safety-system-frontend:latest`

镜像发布为 `linux/amd64` 和 `linux/arm64` 多平台镜像。

Arch Linux 用户也可以通过 AUR 安装：

```bash
paru -S lab-safety-system-git
sudo lab-safety-system-setup
```

`lab-safety-system-setup` 会生成本机生产环境密钥，创建 PostgreSQL 用户和数据库，
写入 `/etc/lab-safety-system/lab-safety-system.env`，启用 systemd 服务，并提示首次
创建系统管理员的命令。

## 环境变量

常用配置通过 `.env` 提供：

```env
APP_ENV=production
APP_HOST=0.0.0.0
APP_PORT=8080
FRONTEND_PORT=8081
APP_IMAGE=docker.io/lightjunction/lab-safety-system:latest
BACKEND_IMAGE=docker.io/lightjunction/lab-safety-system-backend:latest
FRONTEND_IMAGE=docker.io/lightjunction/lab-safety-system-frontend:latest
POSTGRES_DB=lab_safety
POSTGRES_USER=lab_safety
POSTGRES_PASSWORD=必须替换为强密码
POSTGRES_PORT=5432
SECRET_KEY=必须替换为随机长密钥
TOKEN_TTL_SECONDS=3600
UPLOAD_DIR=/app/uploads
STATIC_DIR=/app/public
SSO_ENABLED=false
OAUTH_ENABLED=false
SSO_LOGIN_URL=
OAUTH_LOGIN_URL=
FEDERATED_LOGIN_SECRET=
WEBAUTHN_RP_ID=你的域名
WEBAUTHN_ORIGIN=https://你的域名
CORS_ALLOWED_ORIGINS=
```

`APP_ENV=production` 时，服务会拒绝默认/占位 `SECRET_KEY`、占位数据库密码，以及启用 SSO/OAuth 但未设置安全 `FEDERATED_LOGIN_SECRET` 的配置。
生产环境 CORS 默认只允许 `WEBAUTHN_ORIGIN`；前后端分离或多域名入口可用 `CORS_ALLOWED_ORIGINS=https://admin.example.com,https://lab.example.com` 追加允许来源。

## SSO / OAuth

启用 SSO 或 OAuth：

```env
SSO_ENABLED=true
SSO_LOGIN_URL=https://idp.example.com/sso/login
OAUTH_ENABLED=true
OAUTH_LOGIN_URL=https://idp.example.com/oauth/authorize
FEDERATED_LOGIN_SECRET=必须替换为随机长密钥
```

系统管理员也可以在前端进入 **系统管理 → 全局配置** 调整 SSO/OAuth 开关、身份网关登录 URL 和联邦登录密钥。环境变量仍是首次启动的默认值；一旦在界面保存，数据库中的 `federated_auth` 设置会在后续启动时覆盖这些认证环境默认值。联邦登录密钥不会通过 API 返回，也不会以明文写入数据库，而是使用由 `SECRET_KEY` 经 SHA-256 派生的密钥进行 XChaCha20-Poly1305 加密。密钥输入框留空表示保留现有值；清除密钥前必须先停用 SSO 和 OAuth。

同一页面只读展示 App env、Token TTL、WebAuthn RP ID/Origin、CORS、MCP 状态及以下回调路径。除认证网关设置外，部署级配置仍需修改环境变量并重启服务。

回调地址：

- SSO：`https://你的域名/api/v1/auth/sso/callback`
- OAuth：`https://你的域名/api/v1/auth/oauth/callback`

企业 SSO 网关、OAuth2 Proxy 或 IdP 回调时需要传入 `username`、`email`、`display_name`、`role`、`department`、`exp`、`sig`。`role` 只能是 `lab_member` 或 `visitor`，不能通过联邦登录创建系统管理员。

## Passkey

Passkey 使用浏览器 WebAuthn API。用户必须先用账号密码、SSO 或 OAuth 登录，再在个人资料界面绑定 Passkey。

生产部署必须配置真实 HTTPS 域名：

```env
WEBAUTHN_RP_ID=lab.example.com
WEBAUTHN_ORIGIN=https://lab.example.com
```

## 命令行用户管理

首次部署：

```bash
lab-safety-system users bootstrap-super-admin --generate-password true
```

创建用户：

```bash
lab-safety-system users create \
  --actor admin \
  --actor-password '系统管理员强密码' \
  --username member01 \
  --password 'MemberPass2026!' \
  --email member01@example.com \
  --role lab_member \
  --display-name 实验室成员01
```

重置密码并生成强密码：

```bash
lab-safety-system users set-password \
  --actor admin \
  --actor-password '系统管理员强密码' \
  --username admin \
  --generate-password true
```

密码策略：至少 12 位，并包含小写字母、大写字母、数字和符号。

## 本地源码运行

```bash
git clone --recurse-submodules https://github.com/LIghtJUNction/lab-safety-system.git
cd lab-safety-system
cp .env.example .env
docker compose up -d --build
```

从源码构建整合镜像：

```bash
docker build -f Dockerfile.integrated -t lab-safety-system:latest .
```

## 验证

后端验证：

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

前端实机冒烟验证见 [`frontend/tests/e2e-smoke.mjs`](./frontend/tests/e2e-smoke.mjs)。在本机服务
和测试管理员账号准备好后运行。服务端必须设置 `SSO_ENABLED=true`、`OAUTH_ENABLED=true`，
并确保 `FEDERATED_LOGIN_SECRET` 与测试使用的 `E2E_FEDERATED_SECRET` 相同：

```bash
cd frontend
E2E_BASE_URL=http://localhost:8080 \
E2E_ADMIN_USER=cli_super \
E2E_ADMIN_PASSWORD='替换为实际管理员密码' \
E2E_FEDERATED_SECRET='federated-e2e-signing-key-2026-strong-9f3a1c7b' \
npm run e2e:smoke
```

该脚本覆盖账号密码登录、Passkey 绑定与登录、SSO/OAuth 回调、实验室/用户/邀请注册、
法规/事故/培训/设备/预约/报修、问题照片上传、真实隐患上报、责任认领和整改照片上传。
运行时会保存登录页、系统总览、法规、事故、培训、设备预约、报修、邀请注册和隐患闭环等页面截图。
默认截图目录为 `frontend/test-artifacts/screenshots/<run-id>/`，可用 `E2E_SCREENSHOT_DIR`
指定输出目录。

## 镜像发布

仓库内置 GitHub Actions 工作流 [`Docker Publish`](.github/workflows/docker-publish.yml)，会同时发布到 GHCR 和 Docker Hub。

触发方式：

- 推送到 `main`：发布 `latest`、`main` 和 `sha-*` 标签
- 推送 `v*` tag：发布对应版本标签
- 手动运行 workflow，并可选填写 `version`

手动发布示例：

```bash
gh workflow run "Docker Publish" -f version=v0.1.0
```

Docker Hub 发布依赖仓库 Secrets：

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

## 数据和上传文件

Compose 会创建三个持久化卷：

- `app-config`：首次启动自动生成并持久化的应用密钥
- `postgres-data`：PostgreSQL 数据
- `backend-uploads`：法规附件、事故附件、隐患照片和整改照片

执行 `docker compose down` 不会删除数据卷。只有执行 `docker compose down -v` 才会删除数据库和上传文件。

生产环境应定期执行内置备份命令。备份包会包含 `database.sql`、`uploads/`
附件快照和 `metadata.json`：

```bash
docker compose -f docker-compose.integrated.yml exec app \
  lab-safety-system backup create
```

分离部署时把服务名换成 `backend`。AUR / systemd 部署可以使用：

```bash
sudo -u lab-safety-system lab-safety-system backup create
```

默认备份文件写入上传目录的 `backups/` 子目录，也可以用
`--output /var/backups/lab-safety-system-$(date +%F).tar.gz` 指定输出路径。
备份命令默认拒绝覆盖已有归档；确需覆盖时显式追加 `--force true`。

## 开源许可和声明

本项目使用 AGPL-3.0-only 许可证，详见 [`LICENSE`](./LICENSE)。软件按现状提供，不附带任何明示或默示担保。部署者需要自行负责生产环境的数据安全、账号策略、备份、审计和合规要求。

源码仓库：<https://github.com/LIghtJUNction/lab-safety-system>
