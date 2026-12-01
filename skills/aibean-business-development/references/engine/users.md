# 用户与部门成员

用户账号是人员身份；部门成员是该用户在特定部门的岗位，可能一人多个岗位。成员 `id` 是岗位 ID，`ouid` 是部门 ID，`sid` 是用户权限 SID，不能互换。新用户必须创建在已确定的部门中。

## 查询

- `GET /api/org/user/try-info?account=<账号>`：按账号检查用户；`/org/user/info` 是详情，`/org/user/search?keyword=...` 是模糊搜索，默认可能不含禁用用户，按需求显式 `includeDisabledUser=true`。
- `GET /api/org/user/{account}/positions`：查看岗位；`GET /api/org/member/list?ouid=<部门OUID>&includeDisabledUser=true` 和 `/org/member/detail?ouid=<部门OUID>&account=<账号>`：核实目标部门成员。
- 用户同名需按账号和部门确认。查询不到不一定代表全局不存在或有创建权限；尊重服务端重复与权限校验。

## 新用户及岗位

1. 确认账号、显示名、目标部门及必要属性；读取 [组织](organization.md) 查到准确 `ouid`，先检查账号和部门成员是否存在。
2. `POST /api/org/member/create` 新建用户及其岗位，示意结构：`{"ouid":"<部门OUID>","user":{"account":"<账号>","displayName":"<显示名>","password":"<安全输入>"}}`。在该版本中 `ouid`、新用户账号及密码是业务必需；密码策略以目标环境为准。密码必须由用户通过隐藏输入等安全方式提供，仅在本地进程内构造和发送；不得写入聊天、命令参数、日志、文件、模板或完整请求展示，也不设置默认或猜测密码。如果无法安全输入则等待安全输入，不提交占位值。
3. 不主动赋予 `sysUser`、主管、任务规则或扩展资料。普通创建不隐含创建管理员账户。检查响应后通过成员详情和用户信息回读，报告用户账号、部门和岗位 ID；不要返回密码。

## 已有用户加入部门

优先使用 `POST /api/org/member/add-existing`，请求 `{"ouid":"<部门OUID>","accounts":["<已有账号>"]}`；先核查每个账号和目标岗位，成功后回读成员列表。另一接口 `member/create` 可传 `existUserAccount` 复用用户，但同时提供 `user`、`userCommonInfo` 或任务规则可能覆盖原用户资料，未明确要求时不要传这些字段。不要把重复创建错误当作可以自动更新已有用户的授权。

修改资料、密码重置、禁用、删除及移除岗位需对应用户具体意图；删除用户与移除部门岗位影响不同，不作为创建失败的默认回滚。
