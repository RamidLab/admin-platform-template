# 演示用例：一条商品业务线跑通三层

这份文档只做一件事：用**同一个"商品（Product）"示例域**，把模板族里的三套模板各自跑起来，
让你看到"前端页面 → 后端接口 → MCP 数据服务"整条链路的接线方式。
每条路径都可独立执行，不必三条都跑。

约定：以下命令均在对应目录内执行；`<PASSWORD>` 换成你自己的密码。

---

## 路径 A · 只看前端（不需要任何后端，2 条命令）

`frontend` 自带一个 Nitro mock 服务，登录、菜单、权限码、商品列表都有假数据，
适合先验证 UI 与约定，或做纯前端开发。

```bash
cd frontend
pnpm install
pnpm dev:antd
```

- 打开 <http://localhost:5666>，用页面上给出的 mock 账号登录；
- 左侧菜单 **示例业务 / 商品管理** 就是那条演示页：搜索、新增、编辑、上下架、删除都能点；
- mock 数据在 `apps/backend-mock/utils/mock-data.ts`，接口在 `apps/backend-mock/api/demo/products*`，
  返回结构与真实后端完全一致（`{code: 0, message, data}`）；
- 想切到真实后端：把 `apps/web-antd/.env.development` 里的 `VITE_NITRO_MOCK` 改成 `false`
  （或直接 `VITE_PROXY_TARGET=http://127.0.0.1:8000`），重启 dev server。

---

## 路径 B · 前端 + 后端（推荐的完整演示）

### 1. 起后端

```bash
cd backend
uv venv && uv sync
uv run python manage.py init_system
uv run python manage.py init_local_admin --username admin --password '<PASSWORD>'
uv run python manage.py init_demo_data
uv run python manage.py runserver
```

`init_system` 做的事（幂等，重跑先删 `.init_done`）：
`makemigrations → migrate → init_roles → init_permissions → init_role_permissions →
init_mcp_permissions → init_route_menu → MinIO 建桶（未配置则跳过）→ init_local_admin`。

**不需要 Postgres / Redis / LDAP**：开发库默认 SQLite（`db.sqlite3`），
没配 `REDIS_URL` 时用内存缓存 + 数据库会话，LDAP 是可选增强（`uv sync --extra ldap`）。

跑完你会得到：

| 产物 | 内容 |
|---|---|
| 权限码 | 扫视图自动生成，示例商品是 `AC_2020xx`：菜单 `AC_202000`、列表 `AC_202001`、详情 `AC_202102`、新增 `AC_202003`、更新 `AC_202104`、删除 `AC_202106` |
| 角色授权 | `init_role_permissions` 按"类别 + 动作"规则自动挂，零硬编码；`ADMIN` 拿到全部示例权限（含 `AC_2020xx`）；`SUPER_ADMIN` 角色只挂 `AC_000000` 种子码，**接口放行看 `is_superuser` 标志**，不是展开该码 |
| 菜单 | `init_route_menu` 依据视图上的 `route_name / sub_route_name` 生成 |
| 数据 | `init_demo_data` 播种 5 条中文示例商品（幂等，已存在则跳过） |

### 2. 验一下接口

```bash
curl -s -X POST http://127.0.0.1:8000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<PASSWORD>"}'
```

登录成功会下发 access token，并把 refresh token 写进 HttpOnly cookie。
带上 access token 调示例接口：

```bash
curl -s 'http://127.0.0.1:8000/api/demo/products?keyword=传感器' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>'
```

返回 `{code: 0, message: "成功", data: {total, items, category_options}}`。

### 3. 前端连上它

```bash
cd ../frontend
# .env.development 里 VITE_NITRO_MOCK=false（默认打 http://localhost:8000）
pnpm dev:antd
```

用第 1 步建的 `admin` 账号登录，示例页读的就是真库。

### 4. 前端路由模式说明

模板默认是 **frontend 访问模式**：菜单来自本地路由表
`apps/web-antd/src/router/routes/modules/demo.ts`，示例页用 `meta.authority: ['AC_202000']`
演示页面级权限——比对依据是后端 `/auth/codes` 下发的权限码（守卫将其与 `userInfo.roles`
合并后参与过滤，`AC_000000` 为超管全权码）。注意 `userInfo.roles` 本身是**角色码**
（如 `SUPER_ADMIN`），与 `AC_*` 权限码是两个命名空间，`authority` 里填角色码永远不会命中。

权限控制的三层约定：

- 菜单/页面：`meta.authority` 填菜单权限码（动作位 `00`），无码则路由不注册、菜单不显示；
- 按钮/行操作：同一套权限码 + `useAccess().hasAccessByCodes`；
- 接口：后端 `ActionPermission` 按 `AC_*` 校验，越权 403（`is_superuser` 直接放行）。

想改成后端下发菜单：在 `apps/web-antd/src/preferences.ts` 的 `overridesPreferences.app`
里加 `accessMode: 'backend'`，菜单即改由后端的 `RouteMenu`（`init_route_menu` 生成）提供。
两条路的权限码是同一套，不用改后端。

---

## 路径 C · 加一层 MCP 数据服务（可选进阶）

`mcp-service-template` 是独立的通用数据服务，示例域同样是产品：
`Product` + `ProductPrice`，注册表驱动，一行注册即得 `add_product` / `update_product` /
`delete_product` 一组写工具，查询侧是 `get_product_list`（及价格表等配套查询工具）。
**注意**：后端 `apps/demo_module` 的商品视图直接查 Django ORM，并不会自动 proxy 到 MCP；
路径 C 是「新业务自己接 MCP」的接线示意，不是前端→后端→MCP 的同一实体闭环。

```bash
cd mcp-service-template
uv venv && uv sync
uv run service-mcp streamable-http --host 0.0.0.0 --port 8001
```

让后端把它当外部服务接进来（注册表驱动，不需要装它的包）：

```bash
cd ../backend
export MCP_SERVICES=product
export MCP_PRODUCT_URL=http://127.0.0.1:8001
export MCP_PRODUCT_PREFIX=SM_
uv run python manage.py init_mcp_permissions   # HTTP GET {url}/permissions → 灌进同一张权限表
```

之后业务侧一行调用即可（`utils/mcp_client.py` 统一 proxy，透传当前用户的 JWT）：

```python
from utils.mcp_client import call_mcp

result = call_mcp("product", "get_product_list", token=access_token, ...)
```

参数形状以 MCP 工具自身的 schema（分页/过滤模型）为准。

外部服务的 `SM_*` 权限码与后端自己的 `AC_*` 存在同一张 `rbac_module_permission` 表里，
走同一条检查路径，因此前端不需要为它写第二套权限逻辑。

---

## 验收清单

跑完对应路径后，下面这些应当都成立：

- [ ] A：不装任何后端，前端能登录并展示 5 条商品，增删改都有反馈；
- [ ] B：`manage.py test apps` 全绿（194 个用例，6 个因未装 LDAP extra 跳过）；
- [ ] B：`AC_202001` 未授权的角色访问 `/api/demo/products` 得 403，授权后得 200
      （`apps/demo_module/tests/test_product.py` 就是把这条断言写成了用例）；
- [ ] B：起 Celery worker + beat 后，`django_celery_results_taskresult` 会按周期出现
      `apps.demo_module.tasks.demo_heartbeat_task` 的记录；
- [ ] C：`init_mcp_permissions` 能在权限表里建出 `SM_*` 前缀的条目。

---

## 把它变成你的业务

演示域只是"接线示范"，落地时按这四步替换：

1. **改名**：`backend` 用 `scripts/rename_project.py`，`frontend` 用 `pnpm rename`，
   `mcp-service-template` 用它的 `scripts/rename_project.py`；
2. **换实体**：后端复制 `apps/demo_module` 改模型/视图/序列化器（`module_code` 换一个没占用的号段，
   现有号段：`01` 认证、`02` 资源、`03` 权限、`09` 数据字典、`10` 用户部门、`20` 示例），MCP 侧在
   `crud_factory._ENTITIES` 加一行注册；
3. **加页面**：前端复制 `views/demo/product`（api 层 → `data.ts` 列与表单 schema → `index.vue`），
   改路由模块里的 `authority` 为新权限码；
4. **删演示**：三层的 demo 都可以整体删掉，互不残留。
