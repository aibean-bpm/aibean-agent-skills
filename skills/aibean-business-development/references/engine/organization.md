# 组织和部门

以下路径均为引擎 `/api`，请求和字段按目标环境 Swagger 核实。组织节点的 `ouid`、内部 `sid`、资源 `rsid`、业务 `code` 是不同标识；部门创建和成员列表使用 `ouid`，不能互换。所有长整数 ID 用字符串传递。

## 查询

| 接口 | 用途 |
| --- | --- |
| `GET /api/org/tree` | 不带参数返回当前用户岗位组织路径，不能视作全量组织；显式传入 `parentOuid`、`expand` 时按对应语义查询 |
| `GET /api/org/search?keyword=...` | 名称或编码模糊搜索，结果包含命中及上级树 |
| `GET /api/org/by-code?code=...`、`/org/try-by-code?code=...` | 按业务编码查找 |
| `GET /api/org/by-path?path=...`、`/org/try-by-path?path=...` | 按完整路径查找 |
| `GET /api/org/{ouid}` | 读取指定部门详情 |
| `GET /api/org/ou-level/list` | 查询已有层级描述 |

## 新增部门

确定名称、层级描述、父部门或根部门、需要时的业务编码。按路径/编码查询父级和重复项；同名时使用完整路径消歧。实际权限可能限制可见范围，不得宣称模糊搜索已证明全局无重复。

- 根部门 `POST /api/org/root/create`；子部门 `POST /api/org/{parentOuid}/child/create`。路径决定父子关系，body 的 `parentOuid` 仅兼容字段，不用于替代路径。
- 请求示例：`{"ouName":"<名称>","ouLevel":"<已确认层级描述>","code":"<可选编码>"}`。`ouName`、`ouLevel` 必填，编码允许字母、数字、下划线；`orderIndex` 可选。不要猜测层级、父部门和扩展属性。
- `aclList` 属于权限设置：用户未要求时不填；需要自定义时先读 [安全组与权限](security-groups.md)，不得无意扩大权限。
- 检查业务响应，记录返回 `ouid` 并通过详情或树回读名称、编码、层级和父级。超时先查重确认，不能判断是否创建时停止。

删除会递归删除子部门；移动、删除和批量变动不作为新增失败的自动补救。需要此类操作时以用户具体授权及目标版本接口为准。
