# ESB 数据源定义

用于下拉框、开窗等数据源。流程定义的起点见 [数据源定义模板](../../assets/esb-dsflow.json)，以用户给出的保存样例为依据；模板只定义结构，没有查询节点或数据映射，不代表能返回真实数据。

1. `GET /api/catalog/tree?category=ESB_DSFLOW`；查目录后 `GET /api/esb/dsflow/list?catalogId=<id>`、`GET /api/esb/dsflow/search?keyword=<名称>`，必要时用 `GET /api/esb/dsflow/detail?id=<id>` 核对。
2. 确定名称、编码、输入参数名称/类型、返回行字段/类型及顺序；编码符合 `^[A-Za-z0-9_]+$`，名称和编码长度不超过 200，说明不超过 500。`Parameters` 遵循设计器的两层限制；不确定嵌套层数时以目标设计器为准。
3. 保留 `DSListener` 的系统变量和固定 `Paging`（`start`、`limit`、`sort`），只按需求调整 `Parameters.properties` 和 `yzext.__order`。保留 `DSResponse.Response` 的 `total` 与 `rows`，配置 `rows.items.properties`，同步维护其及 `rows` 上的 `yzext.__order`，保留 `propertyName`。必要时按目标版本核实字段类型及元数据。
4. `POST /api/esb/dsflow/create`：`{"catalogId":"<id>","name":"<名称>","code":"<编码>","definition":"<序列化 JSON 字符串>","description":"<可选描述>"}`。返回后以 ID 回读详情，反序列化并核对结构和字段。

测试已有数据源：`POST /api/esb/dsflow/run`，请求为 `{"flowCode":"<编码>","request":{"Paging":{"start":0,"limit":10,"sort":""},"Parameters":{}}}`；此接口同步测试，结果的 `response.Response` 包含 `total` 和 `rows`，`steps` 记录执行过程。先检查完整定义的节点与副作用，不要默认运行。真实表单读取优先使用 [统一数据源查询](datasource-query.md)，不是直接依赖测试接口返回的执行日志。
