# ESB 业务输出

用于交互接口。基础结构见 [业务输出模板](../../assets/esb-flow.json)，包含 `Listener`、`Response`、`Variables` 和用户样例的系统变量；不包含可产生真实业务结果的中间节点、连线或映射。

1. `GET /api/catalog/tree?category=ESB_FLOW`，用 `GET /api/esb/flow/list?catalogId=<id>`、`/search?keyword=<名称>` 和 `/detail?id=<id>` 查现状。
2. 根据需求定义 `Listener.Schema.QueryParams`、`Listener.Schema.Payload` 和 `Response.Schema.Response`。保留 `yzext` 标记、系统变量和 `Variables`；根据目标设计器维护必要的属性顺序元数据。支持的嵌套/类型以目标设计器校验为准，不能把示例响应字段当固定协议。
3. `POST /api/esb/flow/create`：`{"catalogId":"<id>","name":"<名称>","code":"<编码>","definition":"<序列化 JSON 字符串>","description":"<可选描述>"}`。编码符合 `^[A-Za-z0-9_]+$`，名称和编码长度不超过 200，说明不超过 500。返回后用 ID 查详情、`GET /api/esb/flow/meta/input-output?code=<编码>` 核对。

调用已存在业务流：`POST /api/esb/flow/run`，包含 `flowCode`、`request`（顶层仅 `QueryParams`、`Payload`）、`async`；异步时可选 `queueName`。同步等待返回；异步立即返回 taskId，接受请求不等于执行成功，后续状态查询方式按目标版本确认。执行前读取完整定义并确认副作用。

第一版不自动编排数据库、REST 或其他中间节点；如果用户要求实际业务处理，说明尚需真实节点和映射定义，不能把空模板称作已完成业务功能。
