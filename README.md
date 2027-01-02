# Antigravity 桥接 (`ChickenSoup.AntigravityBridge`)

面向 **Windows 版 Alife（实测 v5.8.4）** 的角色级 MCP 桥接与推理接管插件。在不修改官方程序集的前提下，通过随插件加载和卸载自动清理的 `Lib.Harmony` 运行时钩子，将指定 Alife 角色的桌宠交互、语音、溯忆、桌面感官及已启用的 XML 插件生态暴露为标准 **Streamable HTTP MCP 服务**，并支持按需接管原生消息推理通道至本地持久化 `agy acp` 会话。

> **重要提示**：本插件涉及本地端口监听、第三方插件工具权限授权及外部 CLI 会话调用。正式启用与放行工具前，请务必完整阅读下方「[安全边界与风险说明](#安全边界与风险说明)」。

---

## 核心能力

### 1. 纯净运行时 Harmony 钩子（零底层魔改）
- 完全通过 `Lib.Harmony >= 2.4.3` 在运行时动态拦截 `ChatBot` 消息流与 `Poke` 回执，随插件卸载（`[UninitializeOnUnload]`）自动卸载全部补丁并关闭端口与子进程。
- **无需替换 `Alife.Framework.dll`**，也请**勿与早期版本框架补丁混用**。

### 2. 双模式运行：仅工具桥接 / 接管原生推理
- **纯 MCP 工具桥接模式（默认 `Enabled = true`、`TakeoverEnabled = false`）**：
  - 仅启动本机回环 Streamable HTTP MCP 服务（默认 `http://127.0.0.1:18766/mcp`），不拦截 Alife 原生 LLM 对话。
  - 适合在独立 IDE / Agent 会话中按需调用 Alife 桌宠发声、读取人设、查询回忆或触发角色已启用的插件工具。
- **接管原生推理 + 单一持久化 ACP 会话模式（手动启用 `TakeoverEnabled = true` + `EnableAcpSingleWindow = true`）**：
  - 通过官方 `agy.exe acp` 为当前角色维护一个唯一的持久化长会话，将拦截到的聊天内容路由给 Antigravity 推理并流式回传至聊天窗口，未直接接管的后台提醒收纳进本地事件收件箱。
  - 统一上下文合流入口：支持将 **主聊天窗 / ThemeStudio**、**主人 QQ 私聊**（可配置防抖合并窗口 `500–15000ms`）、**主动事件增强版**（`[源(SEBS)]`）与 **QQ 空间定时任务**（`[System 定时任务指令]`）按角色安全汇入同一会话（后台定时提醒仅在角色空闲时触发，不打断当前说话）。

### 3. 单宿主多角色隔离与工作区自动初始化
- **多角色共享单端口路由**：多个已桥接角色共用同一本机端口，按角色名隔离会话、记忆端点、事件收件箱与工具配置；外部调用可通过工具入参 `character`、MCP URL 查询参数 `?character=角色名` 或 URL 编码后的 `X-Alife-Character` 请求头精确指定目标角色。
- **工作区自动引导（`AutoBootstrapWorkspace`）**：开启后若目标工作区缺少 `AGENTS.md`、`.alife-companion.json` 或 `.agents/rules/character-extra.md`，自动按当前 Alife 角色人设与口语呼吸感规范补齐缺失文件；**绝不自动覆盖已有工作区文件**，在控制台手动点击「重建人设」前会自动备份 `AGENTS.md.bak`。

### 4. 内建核心 MCP 工具 + XML 插件生态动态映射
- **6 项内建核心 MCP 工具**（见下方列表），另附带 `/memory/snapshot`、`/memory/append`、`/memory/recall` 本地回环记忆同步端点。
- **自动扫描并映射角色 `XmlHandlerTable`**（映射为 `alife_xml_*` 工具），并通过 `PokeScope` 精准收回异步或同步工具回执。
- **可视化控制台（`AntigravityBridgeUI`）与按真实插件归属治理**：
  - 支持在原生设置页与 `ChickenSoup.ThemeStudio` 中打开控制台，实时查看全站桥接角色、ACP 运行状态、工作区文件与兼容性扫描报告；
  - 支持穿透第三方拦截闭包（如 TTS 语音拦截器）还原工具的**真实所属插件 ID**，按插件分组展示处理器、函数名、说明与预期映射数；
  - 支持**整插件放行**（为该插件建立工具授权快照）、**逐项放行 / 撤销放行**、**恢复默认**，以及**升级保护**（已有快照的插件更新后新增工具自动标为「待确认」，不经确认不会自动开放）。

---

## 内建 MCP 工具与默认屏蔽规则

### 内建核心工具（6 项）

| 工具名 | 功能说明 |
| --- | --- |
| `alife_list_bridged_characters` | 列出当前所有已启用桥接的 Alife 角色名称、接管状态及事件收件箱待处理条数 |
| `alife_get_character_profile` | 获取指定角色的人设 Prompt、Live2D 支持的表情/动作清单及已挂载插件业务说明 |
| `alife_pet_speak` | 驱动桌宠表现：可选切换表情和动作，并按句号/感叹号等标点分段触发气泡、TTS 语音与口型同步 |
| `alife_get_active_window` | 读取当前 Windows 前台活动窗口进程名与标题（受 `EnableActiveWindowSensor` 开关控制） |
| `alife_read_events` | 读取并可选清空本地事件收件箱（接管模式下收拢的后台 Poke 与系统通知） |
| `alife_scan_compatibility` | 扫描当前角色容器全部已启用模块，输出保留/映射/停用兼容性评估清单 |

### 默认屏蔽清单（`XmlToolCatalog`）
- **默认屏蔽处理器组（`BlockedXmlHandlers`）**：
  `DeveloperTools`, `AcpService`, `ProcessService`, `ExecutionService`, `BrowserService`, `FileService`, `MultimodalInput`, `McpFunctionCaller`, `SkillService`, `LanguageModelRouter`, `TokenStatsModule`, `MemoryReverieModule`, `ContextDedupModule`, `DeskPetService`, `SpeechService`, `FishAudioSpeechModel`, `FishEmotionTuneHandler`
  （主要排除与 Antigravity 原生能力重复、与 `alife_pet_speak` 冲突或仅服务原生推理管线的内部模块）。
- **默认屏蔽高危函数名（`BlockedXmlTools`）**：
  `Write`, `Edit`, `Execute`, `RunCommand`, `KillProcess`。

---

## 前置要求与快速配置

1. **运行环境**：Windows 系统、Alife 客户端（实测 v5.8.4），安装前置依赖 `Alife.Function.FunctionCaller` 与 NuGet 依赖 `Lib.Harmony >= 2.4.3`；若启用推理接管模式，需本机已安装并登录 `Antigravity CLI`（确保 `agy.exe` 可用，留空时自动探测 `%LOCALAPPDATA%\agy\bin\agy.exe` 与系统 `PATH`）。
2. **安装插件**：将压缩包内全部文件解压放入 `<Alife 客户端目录>\storage\Plugins\ChickenSoup.AntigravityBridge\`，确保 `manifest.json` 直接位于该目录下；在客户端重新编译并加载插件。
3. **接入 Antigravity 客户端（MCP 必配 + 伴侣钩子可选）**：
   - 打开控制台顶部新增的 **「Antigravity 客户端接入向导」**，可实时检查 `%USERPROFILE%\.gemini\config\mcp_config.json`、伴侣插件与 `Python 3.10+` 环境。
   - **必配 `mcp_config.json`**（否则 Antigravity 无法发现 Alife 工具）：点击 **「一键写入 / 同步 mcp_config.json」**（操作前自动备份 `.bak`、完整保留其他 MCP 服务、仅写入/更新 `alife-bridge`；绝不修改 `config.json`），或手动将其加入 `%USERPROFILE%\.gemini\config\mcp_config.json`（注意使用官方标准 `"url"` 键且以 `/mcp` 结尾，兼容旧 `"serverUrl"` 键）：

```json
{
  "mcpServers": {
    "alife-bridge": {
      "url": "http://127.0.0.1:18766/mcp"
    }
  }
}
```

   - **可选 `alife-companion` 伴侣钩子**（不装也能正常对话并调 Alife 工具；装了并在本机拥有 `Python 3.10+` 后，才会在每轮结束自动录入 Alife 原生对话记忆、对话前隐式预召回溯忆并维护 `GEMINI.md`）：点击 **「一键安装 / 更新 alife-companion 伴侣钩子」**，插件会自动把内建模板写入 `%USERPROFILE%\.gemini\config\plugins\alife-companion\`（仅对含 `.alife-companion.json` 的角色工作区生效，不干扰普通代码仓库；不修改 `config.json`）。安装或修改后重启 Antigravity 生效。

4. **配置角色设置（多角色必看）**：
   - 在目标角色的「功能模块」中启用 **Antigravity 桥接**，打开 **「Antigravity 桥接控制台」**。
   - 多角色使用时，请为每个角色分配**独立的 `WorkspacePath`**（例如 `D:\AlifeWorkspaces\角色名`），并在配置后**逐个点击「保存到当前角色」**，切勿直接覆盖全局配置，以免多角色串用工作区或人设文件。
   - 如需调整思考深度或模型（如 `gemini-4-neon`、`gemini-4-carbon`、`gemini-4-hydrogen`、`claude-sonnet-5-5`、`claude-opus-5-5`、`gemini-pro-orchestrator-neon` 等，思考强度支持 `low`/`medium`/`high`/`xhigh`），可在控制台直接切换或留空沿用 CLI 默认配置。

---

## 安全边界与风险说明

使用本插件前，请务必知悉以下 **六项安全边界与潜在风险**：

1. **桥接授权不构成操作系统沙箱（本机执行边界）**
   - 桥接插件默认屏蔽了 Alife 侧命令、进程与文件修改类 XML 工具，但**无法限制外部 `agy` / Antigravity CLI 自身已拥有的文件系统读写、终端命令执行或网络访问权限**。
   - 请务必为角色绑定**专用且隔离的工作区目录**，切勿将存放密钥、账号凭据、隐私文档或生产代码的目录设为角色工作区；在「插件工具与手动放行」中放行第三方插件的命令执行、写文件或外网访问工具前，请先展开核对具体参数与说明。

2. **社交消息与群聊防提示词注入边界**
   - **QQ 群聊消息默认不汇入 ACP（`ForwardGroupChatToAcp = false`）**，仅进入本地事件收件箱待查。
   - 即便手动开启群聊汇入，插件也会在群聊轮次强制锁定安全白名单：**仅允许群聊回复与记忆查询类 12 项安全工具**，显式拒绝所有 `execute`/`read`/`edit`/`delete`/`move` 及非白名单工具，且群聊权限仅限单次 `allow_once` 绝不延续至后续轮次。
   - 尽管已有上述隔离，开放群聊仍存在外部成员通过话术诱导角色输出不当回复或触发记忆检索/记录的风险；**非必要场景建议保持群聊汇入关闭，并在控制台正确核对 `OwnerQqId`**。

3. **外部账号合规与平台风控风险**
   - 接管模式依赖调用你本机已登录的 Google Antigravity CLI（`agy acp`）。请仅用于正常个人桌宠交互、合理频次对话与主动提醒，**严禁用于高频并发刷量、多开自动化批处理或任何违反 Google / 服务商服务条款（ToS）的用途**。
   - 因异常调用频率、长上下文并发或账号状态问题引发的配额消耗、限流或账号风控责任，均由使用者自行评估并承担。

4. **本地回环网络切勿暴露至局域网或公网**
   - MCP 与记忆中转接口仅设计监听 `127.0.0.1:18766` 且**无内置远程认证鉴权**。**严禁通过端口转发、反代、内网穿透或绑定公网地址对外暴露该端口**，否则任意可访问该端口的主机都能直接以角色身份调用已开放的 MCP 工具与记忆接口。

5. **第三方插件升级与同名工具变更风险**
   - 插件的工具放行快照与屏蔽规则基于**插件 ID、处理器名与函数名**匹配，无法在运行期静态审计第三方插件更新后的内部实现逻辑。
   - 请仅安装信任来源的 Alife 插件；第三方插件更新后若发现快照下出现「待确认」工具，或即使同名工具升级，都建议重新核对权限并确认后再放行。

6. **Harmony 运行时挂钩与宿主版本兼容性风险**
   - 本插件依赖 `Lib.Harmony` 挂钩 Alife 运行时消息路由与 `Poke` 通路。当 Alife 客户端未来大版本重构内部接口签名时，插件可能出现 Hook 失效或无法编译加载。
   - 若遇到异常，请在客户端停用或移除 `storage\Plugins\ChickenSoup.AntigravityBridge\`，并清理 `Runtime\CompiledPlugins\ChickenSoup.AntigravityBridge.*` 编译缓存后重启客户端即可完全恢复原生状态（本插件不会损坏原生角色存档或记忆文件）。

---

## 目录结构与部署

```text
ChickenSoup.AntigravityBridge/
├── manifest.json
├── README.md
├── Resources/
│   └── companion/              # alife-companion 伴侣钩子模板（供向导一键安装）
└── *.cs                        # 25 个核心源码文件（同步/打包时排除 .csproj、bin/、obj/）
```

---

## 版本记录

- **v1.2.1**（2027-01-02）：新增「Antigravity 客户端接入向导」与内置 `alife-companion` 伴侣钩子模板（`Resources/companion/`），支持实时只读探测 `mcp_config.json`（标准 `url` 键对齐及兼容旧 `serverUrl` 迁移）、伴侣插件与 `Python 3.10+` 环境，并提供手控一键备份写入 `mcp_config.json`（保留其余 MCP 且绝不修改 `config.json`）、一键安装/更新伴侣钩子、复制配置片段与打开 `.gemini\config` 目录。
- **v1.2.0**（2027-01-01）：市场首发，提供可逆 Harmony 运行时钩子、纯 MCP 与持久化 `agy acp` 接管双模式、6 项内建工具与动态 XML 映射、单宿主多角色端口隔离与自动工作区初始化，以及支持穿透第三方拦截器的按插件快照授权控制台。
