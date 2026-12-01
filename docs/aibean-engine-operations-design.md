# AiBean 引擎操作技能设计方案

> 实施进度：引擎操作现已合并到 `skills/aibean-business-development`，引擎参考资料位于其 `references/engine/`。简单流程、ESB 定义和统一查询已做测试环境验证；组织、用户、角色、安全组和 ACL 的说明尚未在线验证。本文保留最初拆分技能的设计历史。

## 目标与范围

新增 `aibean-engine-operations` 技能，让智能体根据用户意图调用 AiBean 引擎 API，完成流程、ESB 等平台配置。技能负责理解场景、查询现状、构造请求、调用和验证；API 契约以目标环境的 Swagger 为准，平台特有定义以设计器、服务端实现和已验证样例为准。

引擎 API 使用 `/api`，业务 API 使用 `/bapi`，两者认证 token 逻辑相同，业务 API 可通过 SDK 连接引擎。本技能优先直接调用引擎 `/api`，不依赖 Biz API 是否提供代理。路径前缀以部署环境为准，地址、目录 ID、账号、样例编码均不硬编码。

第一版聚焦：

1. 查询目录和现有流程；创建“开始事件 → 发起节点 → 结束事件”的简单流程，可配置表单路径、主表/明细表与发起节点字段。
2. 查询和创建 ESB 数据源定义，配置输入参数及返回行字段；测试接口按需调用。
3. 查询和创建仅包含 Listener、Response 的 ESB 业务输出定义，配置输入输出结构；提供已有业务输出的同步/异步调用指引。
4. 通过统一数据源接口查询表、视图和 ESB 数据源，识别统一返回格式。

组织、用户、角色、安全组、表单服务及流程运行纳入架构和接口清单，留待后续实现和验证。第一版不生成复杂 ESB 中间节点、连线、字段映射或数据库语句，也不创建连接器、外部数据源；不创建审批节点。创建只有输入输出节点的 ESB 定义并不意味着已有数据来源、映射或业务逻辑。

## 技能布局

```text
skills/aibean-engine-operations/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── authentication.md
│   ├── api-conventions.md
│   ├── process-design.md
│   ├── esb-datasource.md
│   ├── esb-business-flow.md
│   └── datasource-query.md
├── templates/              # 脱敏且经过验证的 XML/JSON 模板
└── scripts/                # 有实际需要时加入校验和序列化工具
```

按需读取对应领域文档。`SKILL.md` 只放识别任务、选择文档和通用执行规则。Swagger 不整份复制进技能；维护必要的字段约束、调用链、经验证模板和来源版本。参数变化时重新对照目标环境 Swagger。后续增加 `organization.md`、`security.md`、`process-runtime.md`、`form-service.md`。认证规范与既有业务开发技能保持一致，避免出现互相矛盾的登录流程。

与现有 `aibean-business-development` 协作：引擎技能管理流程定义、ESB 与引擎配置；业务开发技能负责本地业务代码、Vue 表单和已有流程元数据消费。涉及同一个远程写操作时按实际调用技能及其适用规则执行，不重复写入。

## 公共执行流程

1. 确定目标环境、当前身份、请求意图以及必要的名称、编码、目录和资源；复用当前会话的安全认证上下文。认证信息不得写入技能、模板、日志、聊天或命令参数。
2. 读取目标环境 Swagger、目录及相关资源；检查重名、编码冲突、引用对象和权限。搜索接口可能是模糊查询，不能把单一搜索结果直接视为编码不存在的证明。
3. 缺少会改变行为的参数时询问；默认值只采用接口或已验证样例确定的值。对用户明确授权的创建操作，参数充分后执行；生产环境、发布/覆盖现有配置、权限扩大和可能产生外部副作用的操作，先展示目标和影响再确认。
4. 构造并本地校验 XML/JSON，调用接口；响应的 HTTP 状态与业务状态均要检查。
5. 回读详情并核对关键配置，报告对象编码、ID、版本、实际状态及未验证部分。创建成功与功能运行成功分别报告。

创建或执行超时后先查状态，不盲目重试；不能可靠判断结果时报告未知。复杂操作部分成功时列出已完成与未完成项，不自动删除或回滚。401/403 时停止在线调用并处理认证问题。ESB 调用即使叫“查询”也可能包含写数据库、外部调用等节点，测试前需识别其副作用；未知时不要自动执行。

## 流程设计

### API

| 用途 | 接口 |
| --- | --- |
| 查询目录 | `GET /api/catalog/tree`、`GET /api/catalog/id-by-path` |
| 查询流程 | `GET /api/process/list`、`GET /api/process/search`、`GET /api/process/detail` |
| 保存设计 | `POST /api/process/save-design` |
| 读取节点与绑定表 | `GET /api/process/meta/nodes`、`GET /api/process/meta/bound-fields` |
| 既有流程版本替换预检 | `POST /api/process/replace-current-version-preview` |

接口的参数和目录类型以目标 Swagger 为准。搜索、列表和详情各有适用参数，不能假设搜索按编码精确匹配。

### 创建步骤

1. 确定流程名称、编码后缀、目录、发起表单路径、是否绑定表、表及字段、主明细关系和节点允许增删行设置；核验表与字段真实存在。数据源、表单路径和编号规则不从示例中默认复制。
2. 基于已验证模板生成 BPMN XML：一个普通开始事件、标记 `isInitiatorStep=true` 的发起用户节点、结束事件、连接线和可在设计器显示的 BPMN 图形信息。发起节点到结束节点的动作按需求与平台约定配置。
3. 在流程级 `flowable:processTablesJson` 配置数据源、表名和 `isDetail`；在发起节点 `flowable:dataControlJson` 配置使用的表、字段以及明细行控制。属性里的 JSON 必须正确 XML 转义。
4. `POST /api/process/save-design` 使用 `mode=CREATE`、`catalogId`、`processCodeSuffix` 和 `bpmnXml`。返回的完整编码由引擎生成；以响应为准。
5. 使用返回 ID 读取详情，核对编码、状态、版本、XML、表单及表配置；有绑定表时读取绑定字段元数据。是否允许发起、运行时行为和持久化结果需要另外验证，不能仅凭保存成功推断。

用户提供的例子在流程级与节点级都有 `canAddRemoveRow`，且值可以不同。当前源码两个解析路径均读取该字段，节点级只对明细表设置允许添加记录；具体合并优先级和增删行行为须在目标版本做运行验证。不能把其中一层的值覆盖另一层，也不能只靠表名判断是否明细。

示例表单路径对应 Vue 文件的相对路径；技能应核对目标项目与运行环境的路径规则。现有业务开发技能中 `itemid`、`taskid` 的约定仍适用，实际物理表结构应核查，不自动变更既有表。保存后若需要修改既有流程，`PUBLISH_NEW_VERSION` 和 `REPLACE_CURRENT_VERSION` 的影响不同；替换先预检并明确确认，不作为创建失败的默认补救方式。

## ESB 数据源

### API 与定义

| 用途 | 接口 |
| --- | --- |
| 列表、搜索、详情 | `GET /api/esb/dsflow/list`、`/search`、`/detail` |
| 创建 | `POST /api/esb/dsflow/create` |
| 调试执行 | `POST /api/esb/dsflow/run` |
| 表单统一查询 | `POST /api/datasource/query` |

创建请求包含 `catalogId`、`name`、`code`、`definition` 和可选描述；`definition` 是序列化后的 JSON 字符串。首版以提供的样例为基准保留 `Name`、`Nodes`、`Variables`、`Schema` 和所需 `yzext` 元数据：

- `DSListener`：保留系统变量和固定 `Paging`（`start`、`limit`、`sort`）；按需求配置 `Parameters`，遵循设计器两层限制。
- `DSResponse`：保留 `Response.total`、`Response.rows` 的固定外层，动态配置 `rows` 的对象字段和类型，并正确维护 `yzext.__order` 等样例元数据。

步骤：确定目录、编码和参数/返回字段 → 查询目录及现有定义 → 构造 JSON 并序列化为字符串 → 创建 → 读取详情核对节点、类型、字段顺序和状态。此阶段只定义接口结构，不宣称已具备查询数据能力。

需要测试已有数据源时，`dsflow/run` 接收 `flowCode` 和包括 `Paging`、`Parameters` 的 `request`；其结果包含 `response.Response.total/rows` 和执行步骤日志。运行前检查整个编排，特别是数据库命令及其他外部副作用；用户提供的示例就是含命令节点的流程，不能默认执行。

## ESB 业务输出

| 用途 | 接口 |
| --- | --- |
| 列表、搜索、详情 | `GET /api/esb/flow/list`、`/search`、`/detail` |
| 创建 | `POST /api/esb/flow/create` |
| 查询输入输出 | `GET /api/esb/flow/meta/input-output` |
| 执行 | `POST /api/esb/flow/run` |

步骤：确定目录、名称、编码、`QueryParams`、`Payload` 和 `Response` 所需结构 → 查重和核对目录 → 构造 Listener、Response、Variables 及系统变量定义 → 将 JSON 序列化为 `definition` → 创建 → 回读详情及输入输出元数据。字段类型、嵌套和元数据按目标需求生成，示例中默认返回字段不作为所有业务的固定协议。

已有业务流可通过 `flow/run` 的 `flowCode`、`request`、`async` 及适用时 `queueName` 执行；同步和异步的完成结果、错误及任务状态应依据目标版本接口核验。运行结果不能证明未经配置的模板能完成业务处理；异步接收成功也不等于业务执行成功。

复杂节点及连线需要另取真实 `definition`、前端节点配置和服务端实现作为依据，确认节点 ID、顺序、映射、凭据引用、错误处理后再扩展；不依据截图猜测序列化格式。

## 统一数据源查询

`POST /api/datasource/query` 同步查询：`dsType=1` 表、`2` 视图、`3` ESB 数据源。根据实际对象配置 `dataSource`、`name`、`fields`、`page`、`params`、`orderBy` 等；查询前先核实目标、字段和必要权限。表和视图不能仅凭名称推断数据源；ESB 类型使用其数据源编码。各类型的参数约束以 Swagger 及实现为准。

统一结果按用户提供的样例读取 `total` 和 `records`；示例中 `total` 为字符串，消费方需兼容实际响应类型。不能把它与 `dsflow/run` 的运行日志及 `response.Response.total/rows` 混用。分页避免无根据地请求大量数据；ESB 类型同样需要考虑编排中的副作用。

## 后续模块接口预留

下表为已在 Swagger 中发现的候选接口，不代表写入语义或完整调用链已验证。

| 模块 | 主要接口 | 待核实的调用流程 |
| --- | --- | --- |
| 组织 | `GET /api/org/tree`、`/org/by-code`；`POST /api/org/root/create`、`/org/{parentOuid}/child/create` | 查询父部门、编码 → 创建 → 回读 |
| 用户/成员 | `GET /api/org/member/list`、`/org/member/detail`；`POST /api/org/member/create`、`/org/member/add-existing` | 区分创建用户与已有用户加入部门、岗位和初始化规则 |
| 角色 | `GET /api/org/role/tree`、`/org/role/by-code`、`/org/role/member/list`；`POST /api/org/role/create`、`/org/role/member/batch/add` | 角色与成员分别查重、创建或关联、回读 |
| 安全组及 ACL | `GET /api/security/group/list`、`/group/members`、`/acl`、`/acl/inheri`；`POST /api/security/group/save`、`/acl/save` | 分别处理组成员与资源授权；核实增量/全量覆盖、继承和有效权限 |
| 表单服务 | `GET /api/form-service/list`、`/detail`；`POST /api/form-service/create`、`/enable` | 核实表单路径、数据表、状态和启用行为 |
| 发起与审批 | `GET /api/process/form/open`；`POST /api/process/form/submit`；任务列表及状态接口 | 核实身份、表单、版本、待办、动作和实例状态；不混淆流程设计和运行 |

流程运行接口的源码注释说明：`header.method=post` 用于发起，`method=process` 用于审批，审批需当前步骤 `pid`；还需核对 `open`、动作、表单数据和待办查询的真实请求。虽然第一版创建的简单流程没有审核节点，后续仍要支持办理其他已有流程的审核。

## 验收和实施顺序

1. **契约与模板**：从目标环境 Swagger 固定本次验证版本；使用脱敏样例建立 BPMN、ESB 数据源和业务输出模板。验证 XML/嵌套 JSON 可解析、字段顺序和属性保留、输入中的特殊字符可安全转义。
2. **流程设计**：在用户认可的测试环境创建独立测试流程，回读 XML、表单、主明细表和节点字段；若运行测试被授权，再验证发起及明细行行为。不得改写样例流程验证。
3. **ESB 结构**：创建两种测试定义，回读并核对输入输出架构；无业务节点时只验定义，不虚报已查询到数据。
4. **查询与执行**：在确认无副作用且得到必要授权的测试流上核对直接测试结果及统一查询结果；测试同步/异步业务流分别验证接收与最终执行状态。
5. **负面路径**：覆盖认证失败、目录不存在、编码冲突、字段不匹配、请求超时或部分成功；确保不盲目重试、不删除已有资源。

正式编写技能前需确认可用于写入和运行测试的环境及测试数据。组织、权限、表单服务和审批场景另按其接口样例与实际使用需求分阶段实现。
