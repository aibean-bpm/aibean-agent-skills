# 流程业务表单

## 文件位置和加载方式

开发表单时先检查用户指定的前端仓库 `public/config.js`：将 `window.adminConfig.localform` 设为布尔值 `true`，使运行壳加载本地表单；`false` 会加载远程服务端表单。只修改该选项，保留其他配置和已有用户改动；交付时说明配置变更。

本地源码开发只直接读写前端仓库：

~~~text
public/form/forms/<relative-path>.vue
~~~

不要调用 `bapi/form/file/save`。`src/views/form/formvue/vform.vue` 在本地模式会按表单相对路径动态加载该文件；表单路径不带 `.vue` 后缀，例如 `expense/ExpenseApply`。

## 创建方式

1. 从 `public/form/forms/templete.vue` 复制最接近的基础结构，再按流程元数据替换表名、字段、标签和校验。
2. `public/form/formConfig.json` 是已注册 `yd-*` 组件及其文件位置的清单；只使用其中已有组件，或先遵循现有组件扩展方式。
3. 阅读相关组件源码并检查 `formConfig.json` 中的实际注册名称和属性，业务字段必须使用已注册的 `yd-*` 字段组件，并传入对应 `fieldSchema`；不要用原生输入控件或裸 Element Plus 输入控件替代。模板使用的 `el-form`、`el-form-item`、`el-row`、`el-col`、`el-table-column` 和操作按钮用于表单容器、布局及表格结构，按模板保留。
4. 流程明细表必须依照 `templete.vue` 使用 `yd-table` 绑定明细数据与表级 `fieldSchema`，通过 `formCore.Grid` 管理行；单元格使用相应 `yd-*` 字段组件，并以 `el-form-item` 的明细表名、行索引和字段名建立校验。`yd-data-table` 是查询数据源的展示表格，不替代可编辑的流程明细表。
5. 根据实际组件源码选用控件，不仅按名称推断：例如 `yd-header` 依赖特定公共表字段，只有模型匹配时使用；选择类字段按数据源配置使用开窗组件，数据源未落实时不得伪造。保留各字段的 `readable` 与 `writeable` 行为，并用运行壳加载检查明细新增、删除、输入与校验。

## 必须遵守的表单协议

- 具体表单通过 `defineModel('formData')` 接收数据，并接收 `formSchema` 与可选 `formContext`。
- 主表字段使用 `formData.<tableName>.<fieldName>` 和 `formSchema.<tableName>.<fieldName>`；显示条件保留 `readable`，组件会基于 `writeable` 控制禁用状态。
- 明细表使用 `yd-table`、对应数组 `formData.<tableName>` 与 `formCore.Grid`；主键、`RelationRowGuid` 和 `RelationParentRowGuid` 的关系不可删除或自行重命名。
- 流程表固定字段 `itemid` 和 `taskid` 均为 `long`：保留 `itemid` 的唯一主键语义；`taskid` 由引擎写入，表单不提供可编辑控件或自行赋值。字段需要展示时只能只读展示。
- 必填和其他可归属于字段的校验写在 `el-form-item` 的 `prop` 与 `rules` 中，名称必须与实际表/字段及明细行索引一致，由运行壳完成校验、滚动和错误字段聚焦；不得在 `validateForm` 中提前重复校验并阻断定位。
- 需要无法用字段规则表达的自定义业务校验时，通过 `defineExpose({ validateAfterForm })` 暴露；运行壳在字段规则全部通过后调用。不要重写运行壳的流程提交、审批记录或任务处理能力。

## 默认表单绑定

本地表单文件和相对路径核对完成后，流程默认表单可通过 Server API 自动绑定；不要调用表单文件管理接口，也不要求用户手工到流程设计器设置路径。调用前必须展示 `POST /api/process/default-form/update` 的完整请求体并得到用户对本次写入的确认。详情见 [流程绑定配置](process-bindings.md)。
