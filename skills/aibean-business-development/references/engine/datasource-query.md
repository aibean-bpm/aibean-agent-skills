# 统一数据源查询

`POST /api/datasource/query` 同步查询表（`dsType: 1`）、视图（`2`）或 ESB 数据源（`3`）。请求需 `dsType`、`name`；表/视图按实际来源提供 `dataSource`，系统内置可为 `default`；ESB 可不传。根据实际需求和目标 Swagger 配置 `fields`、`page`、`params`、`filter`、`orderBy`，限制返回范围，不凭空填写字段或采用超大分页。

例如 ESB 数据源查询：

```json
{"dsType":3,"name":"<数据源编码>","page":{"pageNum":1,"pageSize":10},"params":[{"name":"<参数名>","op":"=","value":"<值>"}]}
```

表/视图的 `name` 是表名/视图名，`fields` 仅包含已核实字段；筛选操作符及参数约束以当前 Swagger 为准。该接口的业务数据使用 `total`、`records`；`total` 在样例中为字符串，按实际结果处理。不要把结果与 `dsflow/run` 的 `response.Response.total/rows` 和步骤日志混淆。

ESB 数据源可能包含数据库写入或外部调用，查询前先查完整定义和副作用；不要因为接口叫查询就假定只读。返回内容可能包含业务敏感数据，只展示用户任务所需内容。
