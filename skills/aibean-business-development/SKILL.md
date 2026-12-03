---
name: aibean-business-development
description: "开发 AiBean Vue 与 Java 业务页面、表单及 CRUD，并通过引擎 API 管理组织、用户、角色、安全组，创建简单流程、表单服务和 ESB 定义、查询数据源。"
---

# AiBean 业务开发与引擎操作

根据用户需求开发本地业务功能或调用 AiBean 引擎 API。以当前项目源码和目标环境 Swagger 为准；本技能中的路径和协议是默认约定，而不是对任意项目的硬编码。只有需要本地开发时才检查前后端目录，单独操作引擎 API 不要求本地业务仓库。

## 任务路由

- 开发本地页面、业务接口或流程关联表单：遵循下方“业务开发”章节，按需读取相关参考文档。
- 创建开始 → 发起 → 结束的简单流程：读取 [简单流程](references/engine/process-design.md)。
- 创建或接入绑定业务表的表单服务：读取 [表单服务](references/engine/form-service.md)。
- 创建 ESB 数据源、业务输出或统一查询数据源：分别读取 [ESB 数据源](references/engine/esb-datasource.md)、[ESB 业务输出](references/engine/esb-business-flow.md)或[统一数据源查询](references/engine/datasource-query.md)。
- 管理组织、用户、角色、安全组和资源 ACL：分别读取 [组织](references/engine/organization.md)、[用户与成员](references/engine/users.md)、[角色](references/engine/roles.md)或[安全组与权限](references/engine/security-groups.md)。

在线操作先读 [临时 API 认证](references/authentication.md)及[引擎 API 约定](references/engine/api-conventions.md)。引擎接口优先使用 `/api`，Biz API 使用 `/bapi`，认证逻辑相同。仅支持上述文档中的流程、表单服务和 ESB 基础场景；流程审批、复杂 ESB 编排和外部连接配置尚不在此技能范围内。

## 引擎 API 工作方式

1. 确定用户目标、环境和身份，读取目标 Swagger，按需查询目录及既有对象；模糊搜索和受权限限制的列表不足以证明全局不存在。
2. 收集必要参数，准备并校验请求。用户明确要求创建且信息充分时执行；涉及生产环境、覆盖或发布已有版本、扩大权限或未知外部副作用时，先说明具体影响并取得确认。
3. 检查 HTTP 与业务响应，成功后回读详情核对；区分定义创建和运行验证。超时先查询状态，不盲目重试或自动删除；无法判断时报告结果不确定。
4. 运行已有 ESB 或通过统一接口查询 ESB 数据源前，检查完整编排及外部依赖；有或可能有外部副作用时先获得对具体执行的授权，影响未知时不要运行。

## 业务开发

## 先决条件与范围

- 需要本地业务开发且用户未提供前端、后端本地目录时，先只询问这两个目录。确认前端存在 `package.json` 和 `src/`，后端存在根 `pom.xml` 及 `aibean-biz-web` 模块；不能假定固定绝对路径。
- 覆盖普通业务 CRUD、流程关联业务的业务数据/表单/列表，以及对既有业务页面的扩展。
- 本地业务开发默认复用既有流程，不新建待办/审批/提交/驳回页面或流转逻辑。用户明确要求创建简单流程时，按上方引擎 API 路由处理。
- 业务 Java 代码统一放入 `aibean-biz-web`，不为业务功能新建 Maven 模块。
- 只在用户已给权限的本地工作区中读写；不要把凭据、令牌或本地环境配置写入源码、文档或提交记录。
- 所有在线 AiBean API（包括 Server API 的 `/api` 与 Biz API 代理的 `/bapi`）调用均需要认证。调用前读取 [临时 API 认证](references/authentication.md)，支持安全登录或使用已有临时令牌；密码和令牌不得发到聊天中。

## 工作方式

1. 先阅读与当前需求直接相关的现有页面、API、实体和配置；不要用示例中的表名、流程编码、IP 或账号作为新功能的默认值。开发列表时读 [前端列表约定](references/frontend-lists.md)，开发 Java 接口时读 [后端约定](references/backend-development.md)。
2. 判断需求是“既有表扩展”“新表业务”还是“流程关联业务”。仅在缺少会影响数据模型、流程编码或菜单名称的信息时提问，并且一次只问一个问题。
3. 需要调用在线 AiBean API 时，先确认当前会话已有可用认证；没有时按认证说明进行安全登录或安全输入临时令牌。认证失败（401/403）后停止在线调用并要求用户重新登录/提供新令牌，不得猜测、重试旧令牌或跳过认证。
4. 新表、字段新增/删除/类型变更必须先让用户确认表和字段。已有物理表（尤其是流程绑定表）只做映射和读写业务逻辑；不得用 AutoTable 修改它。
5. 需要菜单时，先读取已有菜单树推断父级、编码和排序；在写入 `menu/admin/save` 前只确认菜单名称，然后再创建或更新菜单。不要单独实现权限功能。
6. 流程表或默认表单需要在线绑定时，先完成本地文件或表结构的核对，再展示将发送的请求体并取得用户对这一次写入的明确确认。完成后说明改动文件、验证结果、菜单结果和流程绑定结果。

## 流程关联业务

用户提供流程编码后，先通过 Server API 查询 `GET /api/process/meta/bound-fields?processCode=...`；必要时可带 `processVersion`。在前端开发代理下使用相对 `/api` 路径；不要改用旧的 `/bapi/process/meta/bound-fields`。读取 [流程元数据](references/process-metadata.md) 后再生成数据访问、列表和表单。

- 查询失败、没有绑定表，或元数据不足以支持需求时，停止推断并向用户逐项确认表/字段。
- 该接口返回的表和字段是既有流程设计的事实来源；仅做业务开发时不改 BPMN，已绑定表不改物理表。
- 每个流程数据表必须包含 `itemid` 与 `taskid` 两个 `long` 字段：`itemid` 是且只能是唯一主键，`taskid` 由流程引擎写入，不得设为第二主键或由业务代码主动写入。具体映射规则见 [流程元数据](references/process-metadata.md)。
- 需要新增、更新或移除流程表绑定，或者设置流程默认表单时，读取 [流程绑定配置](references/process-bindings.md)。两个 POST 写入都必须逐次展示请求体并获得明确确认。
- 表单开发时读 [流程表单约定](references/process-forms.md)。检查前端 `public/config.js` 并设置 `localform: true`；具体 `.vue` 文件只直接创建或修改在前端仓库 `public/form/forms/`，不能调用表单文件管理接口。流程默认表单需要绑定时，在文件保存并核对相对路径后，通过上述配置 API 更新。

## 交付与验证

- 列表页面以 `src/views/panel/demo/demoApp.vue` 的 `query-custom-panel + vxe-grid` 组合为优先范式；不要保留 mock 数据或 mock 查询函数。
- 后端接口使用项目统一响应和异常机制，前端请求封装在 `src/api/`，并根据变更面运行最小且有意义的前端类型检查/构建与 Maven 编译检查。详见 [验证清单](references/verification.md)。
- AutoTable 配置当前可能允许删除列。除非用户明确确认字段变更和风险，不得通过移除/改变 AutoTable 注解来删除或收窄列。
- 不因本技能默认创建 Git 提交、推送、流程定义或数据库视图；这些动作需要用户明确请求或确认。
