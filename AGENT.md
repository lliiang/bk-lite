# BK-Lite 架构交接文档（AGENT.md）

> 面向二次开发者 / AI 助手的**架构地图与开发切入点**交接文档，基于实际代码探查生成（2026-12）。
> 与 [AGENTS.md](AGENTS.md) 分工：AGENTS.md 是规范、命令与安全红线的权威源；本文件回答"代码怎么组织、数据怎么流、改一个功能从哪里下手"。两者冲突时以 AGENTS.md 和 `specs/capabilities/` 为准。

## 1. 项目一句话

BK-Lite（Blueking Lite）是腾讯蓝鲸开源生态中面向运维管理员的轻量、AI-first 运维平台：Django 中心化后端 + Next.js 主控制台 + 一组采集/执行代理 + BentoML 算法服务，覆盖 CMDB、监控、日志、告警、APM、RUM、作业、补丁、编排、智能助手等产品域。

## 2. 模块地图

| 模块 | 技术栈 | 职责 |
|---|---|---|
| `server/` | Django 4.2 + DRF + Celery + NATS | 中心化 API 与业务引擎，18 个 app |
| `web/` | Next.js 16 / React 19 / AntD 5 / Tailwind 4 / pnpm | 主控制台（Control Console），含 BFF 代理层 |
| `mobile/` | Next.js 15 / React 18 / Tauri 2 | 移动/桌面壳，复用主控制台后端 API |
| `webchat/` | npm workspaces（core/ui/demo） | 嵌入式 SSE 聊天组件库，UMD 产物同步进 `web/public/webchat/` |
| `agents/` | Python(Sanic/uv) + Go | stargazer 采集调度、ansible-executor 作业执行、nats-executor(Go)、webhookd、sidecar-installer(Go)、fusion-collector(telegraf/vector) |
| `algorithms/` | BentoML + MLflow | 6 个算法服务：异常检测、时序预测、日志聚类、文本分类、图像分类、目标检测 |
| `deploy/` | docker-compose（无 helm） | APM/RUM 数据面（自研 Go OTel Collector）、workflow、K8s 采集器、system-vector |
| `specs/` | Markdown | capabilities（约 250 个长期契约）+ changes（339 个变更规格） |
| `docs/adr/` | Markdown | 15 篇架构决定记录 |

## 3. Server 后端架构

### 3.1 入口与路由

- 配置：`server/settings.py` → `server/config/default.py` 用 django-split-settings 加载 `server/config/components/`（base/locale/app/cache/celery/database/drf/log/minio/nats/extra/mlflow，另有可选 enterprise.py）。
- 路由：`server/urls.py` **遍历所有 `apps.*` 自动挂载**到 `api/v1/<app>/`——新增 app 无需改根路由；`openapi/v1/` 静态挂到 `apps.core.openapi.urls`。
- ASGI：`server/asgi.py` → `apps/core/asgi.py`，启动时预热语言缓存。

### 3.2 app 列表与内部分层

`server/apps/` 下 18 个 app：`base`（认证用户）、`core`（公共工具/网关/中间件）、`rpc`、`system_mgmt`（业务用户/组织/通知渠道）、`console_mgmt`（菜单/应用能力）、`node_mgmt`、`cmdb`、`monitor`、`alerts`、`log`、`apm`、`rum`、`job_mgmt`、`patch_mgmt`、`operation_analysis`、`opspilot`、`mlops`、`workflow`、`module_link`。

典型 app（以 cmdb 为例）内部结构：

```
apps/cmdb/
├── models/  views/  serializers/  urls.py
├── services/        # 业务逻辑主战场（cmdb 有 140+ 文件），view 保持薄
├── tasks/           # Celery 任务
├── nats/            # NATS handler（供 RPC 与其他 app 调用）
├── open_api/ 或 openapi_api.py   # 对外 OpenAPI 声明
├── permissions.py  mixins.py     # 域内权限
└── management/  migrations/
```

关键公共设施（二次开发必知）：

| 设施 | 位置 | 说明 |
|---|---|---|
| ViewSet 基类链 | `server/apps/core/utils/viewset_utils.py` | GenericViewSetFun → LanguageViewSet → MaintainerViewSet → AuthViewSet |
| 统一响应格式 | `server/apps/core/utils/web_utils.py` | `WebUtils` 输出 `{data, result, message}` |
| 权限装饰器 | `server/apps/core/decorators/api_permission.py` | `HasRole` / `HasPermission`，每个 view/action 显式校验 |
| 认证中间件 | `server/apps/core/middlewares/auth_middleware.py` | 请求鉴权入口 |
| 组织上下文 | `server/apps/core/utils/team_utils.py` | `get_current_team`：优先 API Secret 注入的 `request._api_current_team`，否则 cookie `current_team` |
| 组织数据隔离 | `server/apps/core/utils/group_query_mixin.py` | `OrganizationQueryMixin`，列表查询按组织过滤 |
| 日志 | `apps.core.logger` | `from apps.core.logger import {app}_logger as logger`，禁 loguru/自建 logger |

用户/组织模型：Django AUTH_USER_MODEL 是 `base.User`（`apps/base/models/user.py`）；**业务用户与树形组织（Group=team）在 `apps/system_mgmt/models/user.py`**。

### 3.3 app 间调用：RPC

`server/apps/rpc/base.py`：

- `AppClient`：本地直调，`__import__` 目标 app 的 nats 模块后 getattr 执行。
- `RpcClient`：跨进程走 NATS request。
- 各 app 封装（如 `apps/rpc/cmdb.py`）按 `IS_LOCAL_RPC` 环境变量切换。**单体部署默认本地直调**；跨 app 取数据一律走 rpc 封装，不要直接 import 别的 app 的 models/services。

### 3.4 对外 API：OpenAPI 网关

- `@openapi_expose` 定义在 `server/apps/core/openapi/decorators.py`，import 期注册进 `registry.py`（fail-closed）。
- 各 app 在 `openapi_api.py` 声明，由 `AppConfig.ready()` import 触发注册（见 `apps/cmdb/apps.py`）。
- 请求路径 `openapi/v1/<service>/<sub_path>` → `views.invoke_view` → `dispatcher.py dispatch()`，含 token_scope、allowlist、调用审计。
- **新增对外 API 一律走此网关，禁止散落 `open_api` 端点。**

### 3.5 异步：Celery 与 NATS

- Celery：`apps/core/celery.py` autodiscover 各 app `tasks/`；beat 调度由 `config/components/celery.py` 的 `_load_beat_schedule` 聚合各 app schedule。
- NATS 服务端：`server/nats_client/management/commands/nats_listener.py` 订阅入队；`nats_client/handlers.py` 的 `nats_handler` 查 `FunctionRegistry`——handler 用 `@nats_client.register` 装饰注册（例：`apps/cmdb/nats/generic_query.py`），`ready()` 时 import 生效。handler 必须校验调用方与 org。

### 3.6 初始化

`apps/core/management/commands/batch_init.py`：单进程按序初始化 system_mgmt（admin/菜单/登录设置）→ cmdb 模型种子（按指纹幂等）→ monitor 插件 → node/alerts/opspilot 等；支持 `--apps`、`--continue-on-error`。**batch_init 完成前服务视为未就绪**（见 `docs/operations/server-startup-dependencies.md`）。

## 4. Web 前端架构

### 4.1 路由与 workspace

- `web/src/app/` 下每个产品域一个目录（cmdb/monitor/alarm/log/apm/rum/node-manager/job/patch-manager/ops-analysis/opspilot/mlops/workflow/system-manager/…），与后端 app 对应，**且各自是独立 pnpm workspace 包**（`pnpm-workspace.yaml` 含 `src/app/*`）。
- Route group：全局 `(core)` 放登录、顶栏和 BFF API；域内 `(pages)` 放页面、`(enterprise)` 放企业版。
- 域内标准结构：`api/ components/ constants/ context/ hooks/ locales/ store/ types/ utils/ capability.ts`。
- 根 layout `src/app/layout.tsx` Provider 链：Session → Locale → Theme → ConsoleLayout → Auth → routeScopedLayout。

### 4.2 请求链与鉴权（BFF 模式）

```
浏览器 useApiClient (src/utils/request.ts, axios)
  → /api/proxy/*  (src/app/(core)/api/proxy/[...path]/route.ts, BFF fetch 转发)
    → NEXTAPI_URL + /api/v1/<app>/...  (Django)
```

- 鉴权：next-auth Credentials（`src/constants/authOptions.ts`、`src/lib/auth.ts`）换后端 token 存 JWT session；`src/context/auth.tsx` 注入 tokenRef，axios 拦截器加 `Authorization: Bearer` 与 `X-BK-Locale`。
- BFF 支持 SSE 透传、超时（`utils/proxyTimeout.ts`）、国密传输（`utils/gmTransport.ts`）。
- 域 API 写法：域 `api/*.ts` 内 hook 调 `useApiClient().get('/cmdb/api/...')`。

### 4.3 菜单、i18n、状态、主题

- **菜单是前端静态 JSON**：各域 `constants/menu.json`（zh/en + patches），由 BFF `(core)/api/menu/route.ts` 按 `NEXTAPI_INSTALL_APP` 聚合下发；权限过滤靠后端——`src/context/permissions.tsx` 调 `/core/api/get_user_menus/`，layout 按菜单 URL 做路由准入。
- i18n：react-intl；全局 `src/locales/{zh,en}.json` + 各域 `locales/*.json`，BFF `(core)/api/locales/route.ts` 按已安装 app 合并，`src/context/locale.tsx` 拉取后灌入 IntlProvider；组件用 `src/utils/i18n.ts` 的 `useTranslation().t()`。**禁止硬编码中文**。
- 状态：全局 React Context（`src/context/`），域内 zustand（如 `cmdb/store/`）。
- 主题：token 真相源 `src/styles/globals.css`（CSS 变量）+ `src/theme/defaults.ts`（语义定义）→ `antd-adapter.ts` 映射 AntD ThemeConfig、`css-adapter.ts` 输出 CSS 变量；双主题经 `src/theme/provider.tsx`。规范见 `web/DESIGN.md`。
- 共享组件：`src/components/` 约 125 个目录，治理见 `web/COMPONENT_GOVERNANCE.md` + `component-ownership.manifest.json`，行为契约在 Storybook（`src/stories`）；升 shared 须 ≥2 真实 app 使用。
- `web/packages/`：`chat-content`（AI 聊天 markdown 渲染）、`isoflow`（vendored 架构图编辑器）。

## 5. 周边模块要点

### agents/

| 代理 | 入口 | 与 server 通信 |
|---|---|---|
| stargazer | `stargazer/server.py`（Sanic） | NATS（`service/nats_server.py` 注册 handler）；含 monitor_plugins 业务监控采集插件 |
| ansible-executor | `main.py` | NATS（`service/nats_service.py`）+ `callback_delivery_service.py` 结果回传 |
| nats-executor | `main.go` | 订阅 NATS（local/ssh/jetstream） |
| webhookd | HTTP webhook 触发 shell | 各域 compose/infra/kubernetes/mlops 下 start/stop/status.sh 安装编排 |
| sidecar-installer | `setup-worker.go` | 节点 sidecar 批量安装，Windows NSIS |
| fusion-collector | `agent/startup.sh` | telegraf/vector 融合采集容器 |

### algorithms/

6 个 BentoML 服务（`classify_*_server`），典型结构：`serving/service.py`（MLService）+ `training/trainer.py` + `cli/bootstrap.py`；`make serving` 启动。契约夹具在 `algorithms/contracts/`。

### deploy/

全部 docker-compose：`deploy/apm/`（自研 Go OTel Collector：receiver/processor/exporter NATS JetStream 组件 + 契约测试）、`deploy/rum/`（Go collector 三入口 gateway/controller/maintainer + golden 契约夹具）、`deploy/workflow/`、`deploy/dist/bk-lite-kubernetes-collector/`（K8s log/metric 采集 YAML）、`deploy/system-vector/`（中心日志 Vector）。

### 数据面关键 ADR（docs/adr/）

- 0003/0006：APM 控制面与数据面分离 → 区域 NATS + VictoriaTraces 管道。
- 0005：CMDB 实例身份用 `inst_uuid`（UUIDv4），跨模块定位只用它。
- 0007：VictoriaLogs 适配器；0011：APM/RUM 独立 VictoriaMetrics。
- 0014/0015：RUM 公网网关与 Redis 热路径。

## 6. 核心数据流

- **采集**：Console 创建采集任务 → server 经 NATS 下发 → stargazer/collector 执行 → NATS JetStream 上报 → server handler 入库/写时序库。术语区分：采集运行（Collection Run）→ 目标采集 → 凭据尝试（见 CONTEXT.md）。
- **日志**：采集端 → 区域 NATS → 中心 Vector（`deploy/system-vector/`）归一化（正文统一 `message`、服务端时间统一 `timestamp`）→ VictoriaLogs。
- **APM/RUM**：SDK → 区域 Collector（OTLP/HTTP 4318，仅内网）→ 按产品域/信号/区域划分的 NATS JetStream Subject → 系统级 Collector → VictoriaTraces/VictoriaMetrics。
- **告警**：领域告警（Monitor/Log/APM/RUM 各自持有生命周期与事实）→ 可选经标准 NATS 契约发事件副本到告警中心（alerts）做跨源聚合/Incident 协同；通知渠道由 system_mgmt 统一配置。**领域告警 ≠ 告警中心事件**。

## 7. 二次开发切入点

### 7.1 新增一个后端接口

1. 在对应 app 的 `models/`（如需）+ `serializers/`（禁 `fields="__all__"`，敏感字段 write_only）+ `services/` 写业务逻辑。
2. `views/` 继承 core 的 ViewSet 基类链或域内 Mixin，显式权限校验（HasRole/HasPermission），响应用 WebUtils。
3. `urls.py` 注册（根路由自动挂载，无需改 `server/urls.py`）。
4. 列表查询套 OrganizationQueryMixin 做组织隔离；多步写包 `transaction.atomic()`，外部副作用放 `on_commit`。
5. 若对外暴露：在 app 的 `openapi_api.py` 用 `@openapi_expose` 声明。
6. 若供其他 app 调用：在 app `nats/` 加 `@nats_client.register` handler，并在 `apps/rpc/` 加封装。
7. 测试：`_pure`/`_service`/`_views` 分层，改动覆盖率 ≥75%；迁移文件必须提交。

### 7.2 新增一个前端页面

1. 域目录 `(pages)/xxx/page.tsx` 建页面（复用 `src/components/` 与 AntD，样式用 token）。
2. 域 `constants/menu.json` 注册菜单（zh/en 两份 + patches）；后端菜单权限同步配置。
3. 域 `api/` 加 hook 走 `useApiClient`。
4. 域 `locales/{zh,en}.json` 加文案，组件用 `t()`。
5. 补 `capability.ts` 与 `__tests__`；共享组件改动看 Storybook 契约。

### 7.3 新增一个产品域（大工程）

后端新建 app（自动路由）+ batch_init 接入 + console_mgmt 菜单/能力；前端新建 `src/app/<domain>/` workspace 包（复制现有域骨架）+ BFF 菜单聚合 + `NEXTAPI_INSTALL_APP`。跨域、难回滚的改动走 Grill 流程并建 `specs/changes/<feature>/spec.md`。

### 7.4 动手前必读

| 改哪 | 先读 |
|---|---|
| server/ 或 agents/ | `specs/capabilities/backend-engineering.md` + platform-security/reliability/engineering-quality |
| 对外 API | `specs/capabilities/openapi-gateway.md` |
| web/src/** | `web/DESIGN.md`（UI 硬约束）、`web/COMPONENT_GOVERNANCE.md` |
| 启动/初始化/部署 | `docs/operations/server-startup-dependencies.md` |
| 术语歧义 | `CONTEXT.md`（采集/告警/APM/CMDB 术语精确定义） |
| 产品取舍 | `PRODUCT.md` |

## 8. 验证速查（详版见 AGENTS.md §4/§10）

```bash
# server（无中间件快速通道）
cd server && DB_ENGINE=sqlite DB_NAME=:memory: SECRET_KEY=cursor-cloud-dev ENABLE_CELERY=true uv run pytest <paths> --no-cov
# web
cd web && pnpm lint && pnpm type-check   # 另有 150+ 个 test:<域>-<特性> 脚本与 Playwright e2e
# workflow 独立门禁
bash scripts/test_workflow.sh            # 生产代码行覆盖率 ≥80%
```

CI（`.github/workflows/`）：server 四项门禁（import-check、migrate-check、celery-runtime-check、monitor-collect-detect-gate）+ mobile/webchat/webhookd/rum-sdk 测试与镜像构建。提交门禁统一走根 `.husky/pre-commit`。

## 9. 红线速记（权威源 AGENTS.md §5–§7）

- 禁 raw SQL / `.raw()` / `cursor.execute`；CMDB 图查询用 FalkorDB 语法且参数化，禁 Neo4j 语法。
- 禁空 except；日志不记密码/token/payload；凭据永不提交。
- 前端禁 `any`、禁硬编码中文；web/mobile 强制 pnpm。
- 下发不伤宿主：资源边界、幂等、可回滚；异步任务状态机 + fencing token，锁内重读判定依据。
- 只改任务范围，拒绝预防性过度设计；中文交流和提交。

## 10. 平稳无损数据迁移升级指南

> 基于仓库既有约束与迁移先例整理。权威源：`specs/capabilities/platform-reliability.md` §2.6/§2.7、`specs/capabilities/backend-engineering.md` §7/§10。

### 10.1 通用硬约束（所有迁移场景）

1. **禁止只测全新环境**：必须验证"存量数据升级"和"部分初始化"路径（platform-reliability.md L53-64 测试矩阵）。
2. **破坏性操作四件套**：dry-run、影响上界、幂等键、断点恢复；schema 演进支持混合版本、分阶段发布（§2.7）。
3. **迁移必须可回退**：交付前 `sqlmigrate` 审 SQL、写显式 reverse；回滚三板斧 = `git revert` + `migrate <app> <target>` + 回退镜像 tag（DEVELOP.md L146-154）。
4. **禁 raw SQL**；批量遍历用稳定 keyset 游标，禁 offset。
5. **多方言可执行**：迁移须在 PG/MySQL/SQLite/达梦/GaussDB/GoldenDB/OceanBase 都能跑；方言差异走 `server/migrate_patch/patches/{方言}/{app}/{migration}.py` 补丁机制（`config/components/database.py` 的 `REPLACE_MIGRATION_MODULE_PATH`），不在迁移里写方言分支。达梦不支持 `LIMIT + FOR UPDATE`，分页锁用 `list_locked_batch` 兼容封装。
6. **门禁自动拦**：pre-commit `check_migrate` 按 `server/scripts/check_migrate/field_library.csv` 校验字段命名；CI `server-migrate-check.yml` 对空 PG 跑 `migrate` + `makemigrations --check` 拦漏迁移；`server-import-check.yml` 拦 import 崩溃。

### 10.2 场景 A：二次开发 schema 演进 —— Expand/Contract 三段式

仓库先例惯例（照抄模式）：

- **扩**：只加可空列/新表，旧代码无感。先例 `apps/node_mgmt/migrations/0043_alter_controllertasknode_password.py`（`SeparateDatabaseAndState` 先扩列）。
- **迁**：数据回填与 schema 变更分离；大回填 `atomic=False` + keyset 分页。先例 `apps/node_mgmt/migrations/0044_encrypt_installer_passwords.py`（reverse=noop，但旧代码兼容读，保证代码可回滚）。
- **收**：加唯一约束/删旧列前先查重消解存量冲突。先例 `apps/system_mgmt/migrations/0045_cross_database_running_guards.py`（查重失败 RuntimeError 阻断）、`apps/opspilot/migrations/0073_skillchannel_unique_skill_type_name.py`（改名消解重复）。
- 二开注意：新表/字段命名与上游区分，迁移依赖链挂在自己 app 末端，减少合并上游时的迁移图冲突。

### 10.3 场景 B：平台版本升级 —— 按启动契约走

- 升级顺序硬契约（`docs/operations/server-startup-dependencies.md`）：`migrate → createcachetable → collectstatic → batch_init → supervisord`；迁移失败保留退出码停容器，**禁 `migrate || true`**。
- `batch_init` 只做幂等初始化（CMDB 种子按指纹哈希幂等）；显示字段回填/实例清洗等运行期收敛或维护窗口手工，不进启动硬门禁。二开初始化逻辑同样遵守此分级。
- 升级 Runbook 模板：`docs/operations/cmdb-instance-uuid-cutover.md`——同一恢复点备份 → 副本演练 → dry-run/apply/verify → 前后端同发。
- 跨域/难回滚升级走 Grill 路径，建 `specs/changes/<feature>/spec.md`。

### 10.4 场景 C：数据库引擎/实例迁移

1. 目标库先跑空库 `migrate` 全量验证（含方言 patch 覆盖自己的新迁移）。
2. 数据搬迁用 Django `dumpdata/loaddata`（ORM 层、方言中立）或数据库级备份恢复工具；应用代码不写搬运 SQL。导出用 keyset 游标分批。
3. 导入后行数 + 业务抽样双校验（如 CMDB `inst_uuid` 一致性、组织关联条数）。
4. 切换窗口：停写 → 终量同步 → 校验 → 切 `DB_ENGINE` 连接 → 冒烟；回滚 = 切回原库，原库保留只读观察期。

### 10.5 场景 D：存量数据治理/回填 —— 维护命令，不是迁移

项目惯例：**大数据清洗走 management command，迁移文件只做 schema**（先例：cmdb `0045_instance_uuid_transition` 仅 schema，清洗另有维护命令；小回填可参考 `apps/system_mgmt/migrations/0039_user_user_id.py` 的 iterator + bulk_update(500)）。

回填命令按四件套实现：`--dry-run` 输出影响上界、keyset 游标 + 断点记录、幂等键重跑不重复、`--limit` 上界；配 verify 步骤，Runbook 放 `docs/operations/`。

### 10.6 迁移交付前验证清单

```bash
cd server
uv run python manage.py makemigrations --check --dry-run   # 无漏迁移
uv run python manage.py sqlmigrate <app> <migration>       # 审 SQL + 确认 reverse
# 存量升级路径测试（禁只测空库）：造旧数据 fixture → migrate → 断言
DB_ENGINE=sqlite DB_NAME=:memory: SECRET_KEY=dev uv run pytest <paths> --no-cov
```

外加：目标方言空库 migrate 通过、副本库演练通过、回滚步骤实测。