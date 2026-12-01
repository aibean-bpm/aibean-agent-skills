# AiBean Agent Skills

此仓库收集可复用的 AiBean 智能体技能：`aibean-business-development` 用于在本地 Vue 与 Java Biz API 工作区开发业务功能；`aibean-engine-operations` 用于通过引擎 API 管理组织、用户、角色和安全组，创建简单流程及 ESB 定义，并统一查询数据源。

智能体调用在线 AiBean API 时，可由用户通过本地隐藏输入安全登录，或安全提供已有临时令牌；本地开发联调使用 `/api/auth/apilogin`。同一令牌适用于 Server API 的 `/api` 与 Biz API 代理的 `/bapi`，但令牌只用于当前会话，不会写入本仓库、业务代码或 Git。

流程元数据查询、流程发起表绑定和默认表单绑定使用 Server API 的 `/api/process/*`；菜单仍使用项目既有的 `/bapi/menu/*` 接口。

## 安装

克隆仓库后，将具体技能目录作为技能根目录的直接子目录链接或复制。不要把整个业务前端或后端仓库放入技能目录。

~~~sh
git clone https://github.com/aibean-bpm/aibean-agent-skills.git
ln -s "$(pwd)/aibean-agent-skills/skills/aibean-business-development" "$HOME/.codex/skills/aibean-business-development"
ln -s "$(pwd)/aibean-agent-skills/skills/aibean-business-development" "$HOME/.agents/skills/aibean-business-development"
ln -s "$(pwd)/aibean-agent-skills/skills/aibean-engine-operations" "$HOME/.codex/skills/aibean-engine-operations"
ln -s "$(pwd)/aibean-agent-skills/skills/aibean-engine-operations" "$HOME/.agents/skills/aibean-engine-operations"
~~~

Codex 使用配置的技能目录（通常为 `CODEX_HOME/skills` 或 `~/.codex/skills`）；deepseek-harness 的本地发现器会扫描 `~/.agents/skills`。两者均读取同一份 `SKILL.md`，`agents/openai.yaml` 仅提供可选的 Codex 界面元数据。详见 [业务开发设计](docs/aibean-business-development-design.md)和[引擎操作设计](docs/aibean-engine-operations-design.md)。
