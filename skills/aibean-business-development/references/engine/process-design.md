# 创建简单流程

仅创建开始事件 → 发起用户节点 → 结束事件。发起节点是平台必需的技术节点，不是审核节点。以 [基础 BPMN](../../assets/simple-process.bpmn) 为结构起点；这是根据用户提供样例脱敏得到的模板，保留了 BPMN 图形信息。它是结构模板；基于同一结构的流程已在测试环境创建，但运行时发起尚未验证。

## 先查询

- `GET /api/catalog/tree?category=PROCESS` 或按路径查 ID。
- `GET /api/process/list?catalogId=<id>&permission=Read`；`GET /api/process/search?keyword=<关键词>&permission=Read`。搜索是按名称、编码、描述模糊匹配且受权限限制。
- 已有流程通过 `GET /api/process/detail?id=<id>` 查看；字段元数据使用 `GET /api/process/meta/bound-fields?processCode=<编码>`，可选 `processVersion`。
- 创建前核实表/字段、数据源和表单在目标环境可用；不知道时先查目标 Swagger 的数据源元数据接口或当地项目，再向用户询问，不能从模板或表名猜。

确认流程名称、编码后缀、目录，表单路径、表及字段、主明细、明细行增删是否需要。无表或表单的情形应确认适用性，未实际验证的情况下不要承诺可发起。表单路径是不含 `.vue` 的相对路径；按目标项目实际装载方式核对。绑定表应符合已有约定：每表 `itemid` 唯一主键，`taskid` 由引擎写入，不主动修改现有物理表。

## 构造和保存

1. 用 XML 解析器设置 `process` 名称、发起节点名、节点表单路径；保留事件、连线和 BPMN DI。不能用直接字符串拼接处理用户输入。编号规则不是必填默认值，除非明确需要且已核实配置，不复制样例编号。
2. 将流程级 `flowable:processTablesJson` 设置为 JSON 数组：每项 `dataSourceCode`、`fullName`、`isDetail`、`canAddRemoveRow`。将节点级 `flowable:dataControlJson` 设置为数组：相同表标识和明细属性、`fields: [{"name":"字段名"}]`，明细行控制用该节点的 `canAddRemoveRow`。把 JSON 字符串写入 XML 属性，由 XML 序列化器处理引号、`&`、`<`。
3. 用户样例中同一明细表流程级 `canAddRemoveRow=false`、节点级为 `true`；这两项独立保留。源码均会读取，合并优先级和实际行增删应结合目标版本验证；不能由表名推断 `isDetail`。
4. `POST /api/process/save-design`：`{"mode":"CREATE","catalogId":"<目录ID>","processCodeSuffix":"<后缀>","bpmnXml":"<序列化 XML>"}`。流程全编码由引擎生成，以响应为准。使用前按目标 Swagger 校验编码规则和字段。
5. 成功后用返回 ID 回读详情，对照名称、编码、版本、状态、XML、表单和两级表设置；有绑定表时查询 `bound-fields`。保存成功不代表已完成真实发起或表单写入测试。

编辑/替换既有流程不属于第一版创建流程；`REPLACE_CURRENT_VERSION` 和 `PUBLISH_NEW_VERSION` 不得作为创建失败的自动重试。
