# 表单服务

表单服务按服务编码、状态和业务主表主键打开或保存业务记录；与流程节点操作不同。目标版本的 Swagger、源码和已存在的配置是事实来源；以下为本项目已核对过的创建和读取方式，并非所有版本通用。沿用 [临时认证](../authentication.md) 和 [引擎 API 约定](api-conventions.md)。

## 创建前核对

1. 确定用户要求的服务用途、目录、编码、表单路径、绑定表、编辑状态和权限；用户已明确或已授权的内容不重复确认。先查 `GET /api/catalog/tree?category=FORM_SERVICE` 和 `GET /api/form-service/search?keyword=...`；搜索受权限限制，最终以服务端唯一性校验为准。复用已有本地表单时核对 `public/config.js` 的 `localform` 及不带 `.vue` 的表单相对路径。
2. 只读核对实际数据库表、字段类型、主键、自增、是否存在明细及当前关联值。每个表单服务绑定表需要单列主键；主表只有一行，明细表可有多行。当前版本的配置校验要求明细关联的父列是父表主键；明细必须有自己的唯一行主键，不能把一个合同下所有行共用的关联列单独设为明细主键。不要只根据字段名猜测关联；缺失或不匹配时说明影响并与用户解决，不擅自改表或历史数据。
3. 明确服务状态的字段读写、是否保存、明细增删和事件。保护主键、关联字段、流水号等托管字段；服务端权限是最终边界。创建前检查目录及权限，不能因创建服务而擅自扩大授权。表单服务使用业务表主键，与流程节点初始化及流程绑定配置分别核对；针对旧表的用户明确约定优先于本技能默认主键约定。

## 创建与回读

目标环境接口存在且用户明确授权创建、表单和表结构明确时，用 `POST /api/form-service/create`。常用字段为 `code`、`name`、`catalogId`、`formPath`、`tableConfigJson`、`statesJson`、`enabled`；后两个 JSON 配置是**字符串**。以下仅示意关系结构，实际表名、字段与状态须以元数据和目标服务端为准：

```json
{
  "tables": [
    {"dataSourceCode":"default","tableName":"主表","tableKey":"主表","isRepeatable":false},
    {"dataSourceCode":"default","tableName":"明细表","tableKey":"明细表","isRepeatable":true,"allowAddRecord":true}
  ],
  "dataRelationship": {"fks":[{"pkTableName":"主表","pkColumnName":"主表主键","fkTableName":"明细表","fkColumnName":"关联字段"}]}
}
```

`statesJson` 可定义 `states` 数组，每项包括状态 `name`、`allowSave` 和按表及字段配置的 `dataControl`；控制结构、可写字段和实际 Action 以目标版本的详情或设计器实现为准。不要套用本次示例的表名、流程编码或个人权限。检查 HTTP 和业务响应，成功后通过 `/api/form-service/detail` 回读表、关系、状态、路径和启用状态；超时先查询，勿盲目重复创建。修改或覆盖已有服务可能影响现有使用者，应先核实影响并按用户授权执行。

## 前端接入与验证

- 发起流程复用 `openPostWindow`；编辑服务复用 `openFormApplication(serviceCode, state, primaryKey, options)`。服务状态来自配置，`primaryKey` 是**主表实际主键值**，不可默认使用行号、任务号或 `itemid`。通过 `modified` 回调刷新列表，并处理未选择或多选记录。
- 在运行壳验证正确的主记录、已有明细、字段读写和明细增删；真实保存后重新读取主表和多条明细才能验证写入、关联与刷新。先确认测试数据和操作在用户授权范围内，不为测试覆盖或删除不属于测试的数据。只验证服务创建、打开或读取时，应明确报告保存未验证。
- 在合同评审案例中，已确认服务创建并回读成功，使用主表 `TaskID` 关联明细表 `TaskID`，明细独立 `ID` 主键，前端成功打开现有主表和明细；该次未执行保存验证。这只是兼容性证据，不代表任意主键方案均适用。
