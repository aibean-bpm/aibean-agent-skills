# 角色与成员

## 接口

- `GET /api/org/role/tree`、`/org/role/search?keyword=...`、`/org/role/by-code?code=...`、`/org/role/try-by-code?code=...`、`/org/role/by-path?path=...`：查角色和父级。
- `GET /api/org/role/member/list?roleId=<角色ID>`：查现有角色成员。返回的 `id` 是角色成员关系 ID，`memberId` 是部门岗位 ID；两者都不是账号或用户 SID。
- `POST /api/org/role/create`：创建角色。
- `POST /api/org/role/member/batch/add`：按岗位 ID 增量添加；`POST /api/org/role/member/save?mode=new`：可指定业务范围地添加单个岗位。

## 创建角色

明确名称、编码、排序，以及是否属于某个父角色。核对父角色 ID、编码和名称后发送 `{"name":"<名称>","code":"<编码>","sort":1,"parentId":"<父角色ID>"}`；顶级角色省略 `parentId`，排序由需求确定，示例中的 `1` 不是业务默认。仅当明确要求并已核实权限影响时填写 `aclList`。回读角色树或按编码核对 ID、父级和名称。

## 添加成员

先在目标部门成员列表获取岗位 ID，读取角色现有成员并核对账号、部门和目标角色。必须明确该角色成员的业务范围：

- 用户明确需要全部业务范围时，`POST /api/org/role/member/batch/add`：`{"roleId":"<角色ID>","memberIds":["<岗位ID>"]}`。当前实现为新增关系设 `businessScope=All`、`includeSubDept=false`，已存在的关系会跳过；批量操作不会调整既有关系的范围。
- 指定部门范围时，`POST /api/org/role/member/save?mode=new`，按 Swagger 传 `roleId`、`memberId`、`businessScope=Selected`、已核实的 `deptOuids` 和 `includeSubDept`。不要凭姓名、账号或部门名称填岗位 ID。

写入后回查成员列表及业务范围，报告已存在、实际新增和未完成项；权限范围有歧义时询问，不自动使用 `All`。删除角色成员使用关系 ID 而非岗位 ID，不能用来自动回滚创建失败。
