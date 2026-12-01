# 安全组、成员和资源权限

安全组由主体成员构成；资源 ACL 决定这些主体对某个资源的权限。创建角色、安全组、设置成员和授权是独立动作，不因创建安全组自动给资源授权。`groupName` 是组名，安全组 `sid` 是主体 SID；资源 `rsid` 是被授权对象，三者不能互换。

## 查询与创建安全组

- `GET /api/catalog/tree?category=SECURITY_GROUP` 获取安全组目录；`GET /api/security/group/list`、`/group/list-by-catalog?catalogId=...`、`/group/list-by-catalog-path?path=...` 查组；`GET /api/security/group/members?groupName=...` 查成员。
- 确认名称、目录和初始成员；目录为空代表根目录。用用户、部门或安全组查询结果取得真实 SID 和类型，不用账号、岗位 ID 或名称代替 SID。当前成员类型支持 `UserSID`、`OUSID`、`GroupSID`。先核对主体身份、组名重复及目录权限。
- `POST /api/security/group/save?mode=new`，body：`{"groupName":"<名称>","catalogId":"<目录ID>","members":[{"sidType":"UserSID","sid":"<已核实用户SID>","orderIndex":0}]}`。无成员时传空数组；根目录省略 `catalogId`。写后查询组及成员，记录组 SID。

## 编辑成员：全量替换

`POST /api/security/group/save?mode=edit&groupName=<旧组名>` 的 body 仍需 `groupName` 和完整目标 `members`。当前实现先删除旧成员再重建：省略或空数组都可能清空成员；仅提交新增成员会移除原成员。先读取全部现有成员，以 `(sidType,sid)` 合并用户明确请求的变化并保留排序，展示增减与完整目标成员；授权后提交，再回读核对。编辑模式下 body 的 `catalogId` 不用于移动目录；移动需单独接口和明确意图。内置组受特殊限制，不擅自修改。

## 资源 ACL

1. 明确资源及其 `rsid`、资源类型、主体 SID、允许/拒绝的具体权限和继承范围。`GET /api/security/acl?rsid=...` 读取当前 ACL；`GET /api/security/acl/inheri?rsid=...` 查看继承预览；`GET /api/security/acl/check-permissions?rsid=...&perms=Read,Write` 检查当前调用方权限，不能当成任意目标用户有效权限的证明。
2. `POST /api/security/acl/save?rsid=<资源RSID>&resourceType=<实际类型>` 的 body 是 ACL 项数组（`sidType`、`sid`、`allowPermission`、`denyPermission`、`inheritable`、`inherited` 等），不是 `{aclList:...}` 包装。服务端默认 `resourceType=CATALOG`；流程、组织、角色、ESB 等资源必须确认并传正确类型，不能对其他类型沿用默认。
3. 此接口保存 ACL 并递归传播继承配置到后代，可能改变下级资源；现有本地项和继承项、允许与拒绝权限都要完整核对。当前响应可能包含服务端合成的 Administrators 展示项，转换器会忽略该 SID；不要把展示项误判为普通可编辑 ACL。仅有展示数据、不清楚如何保留现有 ACL 或传播范围时先核实当前版本的管理端/服务端实现，不提交。
4. 向用户展示具体资源、权限增减和可能影响的后代，获得针对该权限变更的授权后写入；再查询 ACL、继承预览及适当的权限检查。确认 effective 权限时注明验证主体；不能仅凭当前账号的检查结果证明其他用户权限。

应用资源 ACL 由专用接口管理，通用 `/security/acl` 会拒绝应用资源。不要尝试绕过此限制或擅自修改内置管理员权限。
