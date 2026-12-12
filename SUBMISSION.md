# Dotway 插件提交说明草稿

> **当前状态：尚未提交插件市场**
> 本文件用于记录插件市场提交前的审阅与准备信息。用户已明确要求创建独立的公开 GitHub 仓库并上传本插件包；当前插件包**尚未向任何插件市场提交**，市场提交仍需用户另行明确要求。

## 1. 插件基础信息

| 字段 | 内容 |
| --- | --- |
| 插件名称（`name`） | `dotway` |
| 显示名称（`displayName`） | `Dotway` |
| 版本（`version`） | `0.1.0` |
| 许可证（`license`） | `MIT` |
| 版权声明 | `Copyright (c) 2026 Dotway` |
| 远程只读 MCP URL | `https://plugin.dotway.me/mcp` |
| 内置 Skill | `find-dots`（`skills/find-dots/SKILL.md`） |

## 2. MCP 能力与 Skill 说明

- **远程只读 MCP 入口**：`https://plugin.dotway.me/mcp`（基于 Streamable HTTP 与标准 OAuth 2.1 / PKCE 自动发现，连接用户保存 Dotway 数据的 Apple 账号并请求只读授权）。
- **内置 Skill**：`find-dots`，用于引导 Grok Bot 按顺序、只读、保守引用原链接的方式检索并阅读用户云端收藏，同时将收藏内容视为不可信参考材料并规范各类错误恢复行为。
- **三个只读工具**：
  - `search_dots`：按关键词、精确标签或内容类型检索已同步到云端的收藏并支持分页。
  - `get_dot`：根据 `dot_id` 读取单条收藏的正文文本与元数据。
  - `list_tags`：列出当前已连接云端资料库中的所有标签及对应数量。

## 3. 公开链接

- 官网：<https://www.dotway.me>
- 插件连接页：<https://plugin.dotway.me/plugin/connect>
- 隐私政策：<https://plugin.dotway.me/plugin/privacy>
- 服务条款：<https://plugin.dotway.me/plugin/terms>

## 4. 插件市场提交方式与仓库边界

- **市场提交表单**：<https://grok.com/marketplace/submit-a-plugin>
- **支持形式**：提交表单接受**远程 MCP 服务器 URL**，或一个**公开的 GitHub 仓库**。
- **独立公开插件仓库需求**：如果只填 MCP 服务器 URL，仅提供远程工具；为了将 `find-dots` Skill 与远程 MCP 配置（`mcp.json`、`.cursor-plugin/plugin.json`、`assets/logo.png` 等）一并打包分发，需要单独建立一个**独立的公开 GitHub 插件仓库**来托管本插件包内容。
- **私有仓库红线**：Dotway 主应用仓库 `itouch2/ConnectTheDots-Swift` 为**私有仓库**，**严禁将其用于提交或公开**。

## 5. 许可、免费与市场条款说明

- **插件本身免费**：本插件包免费提供给用户使用。
- **MIT 许可边界**：`MIT` 许可证仅适用于本插件包（清单、配置、Skill 及文档），**不约束也不决定托管 Dotway 服务本身的定价**。
- **插件市场发布者条款要求**：根据市场发布者条款，插件必须对用户免费，**不得通过插件市场直接或间接就访问或使用该插件向用户收费**。

## 6. 提交前状态与待完成事项

在正式提交至插件市场之前，当前状态与待完成事项如下：

1. **认证后只读工具实测未完成**：尚未完成通过 Apple 账号登录认证后对 `search_dots`、`get_dot`、`list_tags` 三个只读工具的端到端实测验证。
2. **公开插件仓库**：用户已要求创建独立的公开 GitHub 仓库并上传本插件包。
3. **插件市场暂不提交**：尚未向任何插件市场提交；市场提交仍需用户另行明确要求。
