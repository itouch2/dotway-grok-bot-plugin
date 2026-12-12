# Dotway Plugin for Grok Bot

> **状态说明：尚未提交插件市场**
> 本仓库包含面向 Grok Bot 的 Dotway 插件包，**尚未提交至任何插件市场**。

Dotway 插件通过远程只读 MCP 与 `find-dots` Skill，让 Grok Bot 可以检索和阅读你保存在 Dotway iCloud 资料库中的收藏（dots）。

## 核心特性与边界

- **远程只读 MCP**：服务端点为 `https://plugin.dotway.me/mcp`（Streamable HTTP + 标准 OAuth 2.1 / PKCE 发现），无需手动配置静态 Token 或自定义认证请求头。
- **Apple 账号登录**：用户使用保存有 Dotway 数据的 **Apple 账号** 登录并授权读取自己的 iCloud 私有库，然后批准 Grok Bot 的只读访问权限（`dotway.read`）。
- **只读范围**：仅读取已同步到云端的 dot 文本、标签与原始来源链接；个人感想需单独同意后才会返回。本插件**不能**修改或删除收藏，也不能读取未同步的本地数据、原始图片/视频文件、画布布局或原生合集列表。
- **内置 Skill（`find-dots`）**：位于 `skills/find-dots/SKILL.md`，指导 Grok Bot 正确使用以下 3 个只读工具：
  - `search_dots`：按关键词、精确标签或类型搜索收藏并支持分页
  - `get_dot`：按 `dot_id` 读取单条收藏的正文与元数据
  - `list_tags`：列出云端收藏的所有标签及数量
  - 同时约束顺序调用、原始链接引用、将收藏内容视为不可信参考材料以及 `cloud_auth_required` 等错误恢复方式。

## 在 Grok Bot 中本地测试（自定义连接器）

在正式上架插件市场之前，可以直接在 Grok Bot 中通过添加自定义远程 MCP 连接器来验证完整登录与工具链路：

1. 打开 Grok Bot，进入 **Connect apps** / **Tools & MCP**（工具与连接器设置）。
2. 选择 **Add a custom connector**（添加自定义连接器 / Add Custom MCP）。
3. 选择 **Remote HTTPS** 类型并填写：
   - **名称**：`Dotway`
   - **URL**：`https://plugin.dotway.me/mcp`
   - **认证方式**：留空 / 使用默认 OAuth 自动发现（不要填写静态 API Key 或自定义 `Authorization` 请求头）。
4. 保存并触发连接：按浏览器提示使用持有 Dotway 收藏数据的 **Apple 账号** 登录，确认权限范围后完成授权。
5. （可选）将 `skills/find-dots/SKILL.md` 的说明一并用于测试对话，或在聊天中直接尝试：
   - “列出我在 Dotway 里保存的所有标签。”
   - “帮我搜索 Dotway 中关于某主题的收藏，并读取其中一条的正文和原链接。”

## 仓库结构与公开边界说明

Dotway 客户端及服务端主源码仓库为私有仓库；本插件包只包含公开的插件清单、远程 MCP 入口、`find-dots` Skill、开源许可证与品牌图标，不包含任何服务端源码、密钥、凭据或本机路径。本目录作为独立的公开 GitHub 插件仓库提供，但目前尚未提交至任何插件市场。

```text
dotway-grok-bot-plugin/
├── .cursor-plugin/
│   └── plugin.json
├── mcp.json
├── skills/
│   └── find-dots/
│       └── SKILL.md
├── assets/
│   └── logo.png
├── LICENSE
├── README.md
├── STATUS.txt
└── SUBMISSION.md
```

## 公开链接

- 官网：<https://www.dotway.me>
- 连接页：<https://plugin.dotway.me/plugin/connect>
- 隐私政策：<https://plugin.dotway.me/plugin/privacy>
- 服务条款：<https://plugin.dotway.me/plugin/terms>
