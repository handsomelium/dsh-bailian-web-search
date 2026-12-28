# DSH 本地联网搜索网关

**百炼 Token Plan（团队版 / 个人版）与 DeepSeek 官方 API 双线路 · DSH Desktop 插件 · Windows 便携安装包**

版本：**v1.2.0**　｜　更新日期：**2026-12-24**　｜　适用平台：**Windows 上的 DeepSeek Harness（DSH）Desktop**

仓库地址：<https://github.com/handsomelium/dsh-bailian-web-search>

---

## 1. 下载

便携安装包已放在本仓库根目录：

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| [`bailian-web-search-portable-1.2.0.zip`](./bailian-web-search-portable-1.2.0.zip) | 56,047 字节 | `f8602cc5e477b710a869b086c86555d03e26c70383a9db9da31ecb9e58529b34` |

同时提供 [`SHA256SUMS.txt`](./SHA256SUMS.txt)。PowerShell 校验方法：

```powershell
Get-FileHash -Algorithm SHA256 .\bailian-web-search-portable-1.2.0.zip
```

便携包**不包含**真实 API Key、运行日志、统计状态、本机备份或截图，只有程序、DSH 插件、测试、安装/卸载脚本和说明。

> 压缩包安全提示：只从本仓库或你信任的来源下载。安装脚本会修改当前用户的 DSH profile 并注册登录自启任务，建议先看本文或使用 `-WhatIf` 预览。

---

## 2. 它解决什么问题

这是给 DeepSeek Harness（DSH）桌面版使用的本地搜索网关与界面插件：

- **Dock 只保留一个联网搜索开关和一个 `ⓘ` 详情图标**；累计搜索次数、Token 等数字不再直接显示在底部，只在点击图标后的弹窗中查看。
- **空白「新会话」主页立即显示（v1.2.0）**：打开全新会话、还没发送任何消息时，输入卡片下方就能看到开关和 `ⓘ`，不需要先聊一轮；进入对话后由原有底部 Dock 接管，不会出现两份控件。
- **一个开关控制两条原生搜索线路**：
  - 百炼 Token Plan：百炼 Responses API 的原生 `web_search`；
  - DeepSeek 官方 API：DeepSeek Responses API 的原生 `deepseek_web_search`。
- **用量可观测**：弹窗展示总 Token、输入/输出、缓存、推理 Token、搜索次数、成功率、线路卡片、模型明细、按天趋势和最近请求。
- **本地隐私边界清晰**：网关只监听 `127.0.0.1:18765`；API Key 只随 DSH 原始请求头转发，不写入磁盘或日志；日志只记录请求元数据。
- **可迁移**：便携安装脚本自动部署网关、插件、Provider 配置、登录自启，并做到幂等、备份和可卸载。

---

## 3. 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11；自启使用任务计划程序和 VBS，非 Windows 不适用 |
| DSH | 已安装 DSH Desktop，并且至少启动过一次，使 `%USERPROFILE%\.dsh\profiles\desktop\` 存在 |
| Node.js | **18 及以上**；已实测 Node.js **v24.19.0**，无第三方 npm 依赖 |
| PowerShell | Windows PowerShell 5.1 或 PowerShell 7；按本文命令用 `powershell` 即可 |
| 网络 | 能访问百炼 Token Plan 网关和/或 `api.deepseek.com` |
| 权限 | 能写当前用户的 `%USERPROFILE%\.dsh` 并注册当前用户的计划任务；不需要管理员权限 |

---

## 4. 快速开始（新电脑迁移看这里）

### 第一步：获取并解压

在本仓库页面点击 `Code → Download ZIP`，或克隆后解压便携包：

```powershell
git clone https://github.com/handsomelium/dsh-bailian-web-search.git
cd .\dsh-bailian-web-search
Expand-Archive -LiteralPath .\bailian-web-search-portable-1.2.0.zip -DestinationPath .\portable
cd .\portable\bailian-web-search-portable
```

也可以直接把便携 zip 复制到新电脑任意目录再解压。下面命令以已进入解压后的 `bailian-web-search-portable` 目录为例。

### 第二步：可选预览与安装

```powershell
# 只预览，不修改文件
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -WhatIf

# 正式安装
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

安装脚本会：

1. 把运行文件复制到 `%USERPROFILE%\.dsh\bailian-web-search\`（可用 `-InstallDir` 自定义）。
2. 自动找到本机 Node（或使用 `-NodeExe`），将路径写入安装目录的 `node-path.txt`。
3. 备份并更新 DSH profile 的 `cordis.patch.yml`、`package.json`：只增补/修正本插件的依赖、bundle 及 `llm-pi-ai` 下的 `bailian-tpp` / `deepseek-api` 路由；保留其他 Provider、模型和用户配置，不改已有默认模型。
4. 把插件同步到 `%USERPROFILE%\.dsh\profiles\desktop\node_modules\dsh-bailian-search-toggle\`。
5. 注册当前用户登录自启任务 `DSH-Bailian-Web-Search-Relay`，启动隐藏的本地网关，并检查 `http://127.0.0.1:18765/__search/status`。

### 第三步：配置自己的凭据

在 DSH 的凭据设置里配置（不是写进仓库或 YAML）：

- `BAILIAN_TPP_API_KEY`：百炼 Token Plan 的 `sk-sp-...` Key；团队版和个人版 Key 按你的订阅填写。
- `DEEPSEEK_API_KEY`：仅当你准备使用 DeepSeek 官方 API 线路时需要。

安装脚本不读取、不覆盖、不复制 `%USERPROFILE%\.dsh\.credentials.yaml`。**换电脑时不要把他人的凭据文件或 Key 提交到 Git。**

### 第四步：完全重启 DSH Desktop

首次安装或升级 Provider/插件后，请**完全退出并重新打开 DSH Desktop**，而不仅是刷新页面。加载 v1.2.0 后，点击「新会话」即可在空白主页的输入卡片下方看到 `联网搜索` 开关与 `ⓘ` 图标；已有对话中也会在底部 Dock 显示同样一组控件。

### 第五步：检查运行状态

```powershell
Invoke-RestMethod http://127.0.0.1:18765/__search/status | ConvertTo-Json -Depth 6
```

正常应看到 `ok: true`、`enabled` 为当前开关状态，以及 `routes` 中两条线路：

- `bailian` → `/v1/responses` → `web_search`
- `deepseek` → `/deepseek/v1/responses` → `deepseek_web_search`

> 新安装尚无 `state.json` 时默认开启；在界面明确关闭后会持久化为关闭。

---

## 5. 工作原理

```text
DSH 对话 / 工具调用
   │  模型提供方由 DSH 模型选择器决定
   ├─ provider: bailian-tpp ──► http://127.0.0.1:18765/v1/responses
   │                                │ 开关 ON：请求若未自带搜索工具，追加 { "type": "web_search" }
   │                                ▼
   │                         token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/responses
   │
   └─ provider: deepseek-api ─► http://127.0.0.1:18765/deepseek/v1/responses
                                    │ 开关 ON：追加 { "type": "deepseek_web_search" }
                                    ▼
                               https://api.deepseek.com/responses
```

- 网关是 DSH 请求的本地反向代理，不是公网服务，只监听回环地址。
- **开关 ON**：在 Responses API 请求的 `tools` 中附带对应模型的原生服务端搜索工具；是否真正发起搜索仍由模型判断。
- **开关 OFF**：不追加任何搜索工具，请求体保持原样；普通对话仍经过网关并记账，但不会由本插件触发原生搜索。
- 工具注入是幂等的：请求已经带有对应工具时不会重复添加；百炼与 DeepSeek 的工具类型不会混用。
- **密钥只转发**：Authorization 来自 DSH 自身配置，网关不落盘、不写日志、不自行发起额外请求。
- **日志仅元数据**：时间、线路、模型、HTTP 状态、耗时、Token 统计、搜索次数等；不保存提示词、搜索词、回答或密钥。

### 5.1 这个开关不等于“断网”

它只控制本插件对模型原生搜索工具的注入。DSH 自带的 `web_fetch` 等普通工具不受此开关控制，仍可能直接抓取网页。关闭开关后，如果模型仍通过 `web_fetch` 读取网页，属于 DSH 自身工具行为，不是本插件或百炼原生搜索被调用。

---

## 6. 三条可选线路

| 线路 | DSH Provider / 模型 | 本地入口 | 上游与附带工具 | 费用口径（以官方当期规则为准） |
|---|---|---|---|---|
| 百炼 Token Plan（团队版） | `bailian-tpp`，如 `deepseek-v4.1-flash-1214`、`qwen4-max` 等原有模型 | `/v1/responses` | 百炼 Token Plan 网关；开启时追加原生 `web_search` | 模型及内置搜索工具按百炼规则计入对应套餐 **Credits** |
| 百炼个人版 Token Plan | 复用 `bailian-tpp`，或自建使用个人 Key 的 Provider | `/v1/responses` | 同上；Key 由百炼自动识别订阅类型 | 扣个人版自己的 Credits，与团队版额度独立 |
| DeepSeek 官方 API | `deepseek-api`（显示名「DeepSeek 官方搜索」）/ `deepseek-flash` | `/deepseek/v1/responses` | `api.deepseek.com`；开启时追加 `deepseek_web_search` | 官方文档说明该服务端搜索工具本身不按次收费，**模型 Token 单独计入 DeepSeek 官方账单** |

底部开关是**全局开关**，对两条线路同时生效；实际走哪条上游由当前 DSH 模型选择器决定。

### 6.1 个人版 Token Plan 兼容吗？

**协议兼容；已用团队版 Key 做真实请求验证，但没有用个人版 Key 实测。**

依据阿里云官方文档：个人版与团队版都是 Token Plan，均由 API Key 自动识别；使用 Token Plan Key 与 Base URL，并在 Responses API 中支持内置 `web_search`，分别扣各自 Credits。

本网关不需要针对个人版改代码：它不解析 Key、不改上游地址，只把 DSH 传入的 Bearer Key 原样转发到同一个 Token Plan 网关，并追加官方内置工具声明 `{ "type": "web_search" }`。

**只使用个人版**：在 DSH 凭据里把 `BAILIAN_TPP_API_KEY` 设为你的个人版 Token Plan Key，选择任意个人版支持的模型即可；变量名沿用 `BAILIAN_TPP_API_KEY` 不影响使用。不要填入按量付费 DashScope Key，它不能用于 Token Plan。

**团队版和个人版都保留**：可增加同级自定义 Provider，并用独立凭据变量。例如在已有 `llm-pi-ai.config.providers` 下追加：

```yaml
bailian-tpp-personal:
  displayName: "百炼个人 Token Plan"
  apiKeyEnv: BAILIAN_TPP_PERSONAL_API_KEY
  api: openai-responses
  baseURL: http://127.0.0.1:18765/v1
  models:
    - id: deepseek-v4.1-flash-1214
      name: deepseek-v4.1-flash-1214
      input:
        - text
        - image
```

然后在 DSH 凭据中设置 `BAILIAN_TPP_PERSONAL_API_KEY`。具体可用模型以个人版官方列表为准；不在套餐内的模型会被上游拒绝。统计中这两条百炼 Provider 会合并显示为「百炼 Token Plan」，仍可按模型和请求明细区分。

### 6.2 如何切换到 DeepSeek 官方 API 的联网搜索

安装器已增加可选 Provider `deepseek-api`，但**不会改默认模型，也不会自动向 DeepSeek 官方 API 发请求**。

1. 确认 DSH 凭据已有有效的 `DEEPSEEK_API_KEY` 和足够余额。
2. 完全退出并重新打开 DSH Desktop（首次加入新 Provider 后需要重新加载）。
3. 在 DSH 模型选择器中选择提供方「**DeepSeek 官方搜索**」→ 模型「**deepseek-flash**」。
4. 之后新请求会走本地 `/deepseek/v1/responses`，开启时附带 `deepseek_web_search`；如果底部是关闭状态则只转发普通请求。
5. 点 `ⓘ` 打开用量弹窗，「搜索线路」里会出现 `DeepSeek 官方 API` 的计数，最近请求行也会标注来源。
6. 想回百炼：在模型选择器切回 `bailian-tpp` 下的模型即可。

实现说明与边界：

- 按 DeepSeek 官方文档，`deepseek_web_search` 是给 `deepseek-flash` 使用的服务端工具。开启思考时可能进行多步深度搜索；普通模式为普通搜索。本插件只附带 `deepseek_web_search`，不同时附带 `deepseek_read_url`，更不会与百炼 `web_search` 混用。
- 官方搜索工具免费不等于免费使用模型：搜索产生的上下文和思考仍会形成输入/输出 Token，并计入 DeepSeek 官方 API 账单。
- **本机没有向 DeepSeek 官方真实上游发出过请求**，以避免未经确认消耗你的 `DEEPSEEK_API_KEY`。该路径通过官方协议核对、纯函数注入测试和 SSE/usage 归一化单元测试验证。首次真机切换如遇报错，请先检查 Key、余额和官方接口变化。
- 若模型选择器暂时看不到新 Provider，先彻底重启 DSH；仍看不到时检查 `cordis.patch.yml` 中 `deepseek-api` 是否位于 `llm-pi-ai` 的 `config.providers` 下。
- DSH 原先内置的 `deepseek-official` / `deepseek-search-api` 搜索工具与这里的 `deepseek-api` 自建 Provider 不同；原有 DeepSeek 内置搜索的关闭保护保持不动。

---

## 7. 界面与用量口径

### 新会话主页即时显示（v1.2.0）

- DSH 原生只在 `conversation.composer.dock` 槽位的 `composer` 状态下渲染 Dock；全新空白会话使用的是 `conversation.hero.frame` 的 hero 布局，因此 v1.1.0 的控件要等第一轮对话后才出现。
- v1.2.0 新增一个仅在 hero 主页激活的只增层：它先原样渲染原有 `children`（不修改输入框或其他插件），再把同一个 `SearchWidget` 通过 Portal 挂到原生 `[data-composer-dock]` 容器下方。外观与普通对话底部 Dock 一致，仍然只有「开关 + ⓘ」，没有累计用量文字。
- 离开 hero 进入对话后，该层自动退出，只保留原有 `conversation.composer.dock` 的注册，不会重复渲染。
- 本机实测：在无消息的空白新会话中只看到一组控件，能在主页上直接切换 ON/OFF，并能打开、关闭完整的「联网搜索用量」弹窗；未自动发送消息或产生额外模型费用。

### 底部 Dock

- `🌐 联网搜索 · 已开启 / 已关闭 / 检查中 / 代理未启动`：点击切换全局开关。
- `ⓘ`：仅作为详情入口，不再在旁边展示累计搜索次数或 Token。

### 「联网搜索用量」弹窗

点击 `ⓘ` 打开，支持 `Esc` 关闭。展示：

- 总 Token、输入 Token、缓存命中、输出 Token、推理 Token、搜索次数、请求数与成功率；
- **搜索线路**卡片：百炼 Token Plan / DeepSeek 官方 API 各自的请求数、Token、搜索次数；
- 模型明细、按天趋势（`Asia/Shanghai` 日期口径）与最近请求列表；
- 最近请求的来源标签、注入状态与搜索计数。

### 重要口径

- **原始 Token 数不等于 Credits，也不等于现金账单。** 实际扣减以百炼控制台或 DeepSeek 平台账单为准。
- 缓存命中 Token 已包含在输入 Token 中；推理 Token 已包含在输出 Token 中。
- 百炼搜索次数按原生 `web_search` 工具调用计数（综合 `tool_usage.web_search.num_requests`、`x_tools.web_search.count`、usage 中的搜索字段及观察到的 `web_search_call`）。
- DeepSeek 搜索次数优先取最终 `usage.server_tool_use.tool_search`，即成功搜索查询数；一次工具调用可包含多条查询。字段缺失时才退回观察到的 `web_search_call` 数量。
- 日志是本地纯文本 `events.log`（仅元数据），`state.json` 保存开关；两者都在安装目录、不进入便携包。
- 插件只记录经过本地网关的请求；直接用 `web_fetch` 或其他不经过网关的工具不会出现在统计中。

---

## 8. 换电脑迁移详解

### 8.1 推荐步骤

1. **旧电脑**不需要复制安装目录或日志；直接把本仓库的便携 zip 带到新电脑即可。
2. **新电脑**先安装 DSH Desktop 并启动一次，确认 `%USERPROFILE%\.dsh\profiles\desktop\` 已生成。
3. 安装 Node.js 18+，例如 Node 24；在终端确认 `node --version` 可用。若未加入 PATH，安装时加 `-NodeExe "完整路径"`。
4. 解压 `bailian-web-search-portable-1.2.0.zip`，核对 SHA-256，运行 `install.ps1`。它会根据新电脑的实际用户目录、DSH profile 和 Node 路径部署，不依赖旧电脑的 `C:\Users\...` 路径。
5. 完全重启 DSH Desktop，配置新电脑自己的 `BAILIAN_TPP_API_KEY` / `DEEPSEEK_API_KEY`。
6. 点击「新会话」确认空白主页的输入卡片下方立即出现开关和 `ⓘ`（进入对话后底部 Dock 也会显示），并检查状态接口与自启任务。

### 8.2 哪些东西会/不会迁移

| 项目 | 是否随便携包迁移 | 说明 |
|---|---|---|
| 网关程序、插件、路线配置生成逻辑、测试 | ✅ | 全部在 zip |
| Provider 配置 | ✅ 自动生成到新电脑 profile | 安装器幂等修改并保留其他配置 |
| Node 路径、登录自启任务 | ✅ 自动重新探测/注册 | `node-path.txt` 为新电脑动态生成，任务指向新安装目录 |
| API Key | ❌ 不带 | 在新电脑 DSH 凭据中重新填写 |
| 累计统计、最近请求日志、当前开关状态 | ❌ 不带 | 新电脑重新从零计数；新装默认开启 |
| 旧电脑截图/本机备份 | ❌ 不带 | 不进入仓库和 zip |

### 8.3 自定义安装示例

```powershell
# 自定义安装目录、Node 路径（路径含空格时加引号）
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 `
  -InstallDir "D:\tools\dsh-web-search" -NodeExe "C:\Program Files\nodejs\node.exe"

# 只部署文件和配置，不注册自启任务
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -SkipAutostart
```

默认安装到 `%USERPROFILE%\.dsh\bailian-web-search`。若新电脑已有 DSH 自定义 Provider，脚本会保留不相关项；仅更新本插件相关的 `bailian-tpp`、`deepseek-api`、依赖和 bundle。

### 8.4 重复安装 / 升级

- 安装器是幂等的：已是最新时不会重写 profile，也不会额外生成备份。
- 需要更新时，先把旧 profile 备份到 `<安装目录>\backup\install-时间戳\`，再原子写入。
- 已安装用户可直接运行安装目录里的 `install.ps1` 做原地升级；脚本能识别“从已安装目录运行”，不会自我复制失败。
- 移动安装目录后请重新运行 `install.ps1`，让计划任务更新路径。

### 8.5 不想用安装脚本时

手工部署至少需要安装目录中的 `server.js`、`start-proxy.vbs`、`plugin\`、`lib\provision.cjs`：在新电脑运行 `node .\lib\provision.cjs --profile-dir ... --install-dir ...`，同步 `plugin\` 到 profile 的 `node_modules\dsh-bailian-search-toggle\`，写入本机 Node 路径并自行配置启动/自启，最后重启 DSH。强烈建议直接用安装脚本，避免路径、备份或任务遗漏。

---

## 9. 自检、测试与排错

### 9.1 状态、报告与任务

```powershell
# 网关状态：enabled、routes、版本等
Invoke-RestMethod http://127.0.0.1:18765/__search/status | ConvertTo-Json -Depth 6

# 聚合报告（只读）：也可在界面点 ⓘ
Invoke-RestMethod http://127.0.0.1:18765/__search/report | ConvertTo-Json -Depth 8

# 查看自启任务
Get-ScheduledTask -TaskName 'DSH-Bailian-Web-Search-Relay' | Get-ScheduledTaskInfo
```

### 9.2 离线单元测试（无需 API Key、不访问网络）

在解压后的便携包根目录运行：

```powershell
node .\tests\relay.test.cjs
node .\tests\provision.test.cjs
```

- `relay.test.cjs`：**14 项通过**。覆盖两线路 ON/OFF 注入、工具冲突保留、已有工具不重复、DeepSeek/Bailian usage 归一化、搜索计数优先级、分片 SSE 事件、报告按线路/模型分组与旧日志兼容。
- `provision.test.cjs`：**8 项通过**。覆盖全新 profile、已有 profile、保留自定义模型/Key 名、CRLF/BOM、异常拒绝、package.json 更新、幂等与备份。

### 9.3 常见问题

| 现象 | 处理 |
|---|---|
| Dock 显示「代理未启动」或离线 | 运行安装目录的 `start-proxy.vbs`（隐藏启动并等待），再查 status；检查任务和 18765 端口是否被占用 |
| 开关能切但新请求没带搜索 | 确认请求经过对应 Provider；查看 `events.log` 的 `injected` / `injectedTool`；开关只影响之后的请求 |
| 切了模型但线路没变 | 核对模型选择器当前 Provider；默认仍是 `bailian-tpp/...`，官方线路必须选到 `deepseek-api/deepseek-flash` |
| 官方线路在模型选择器看不到 | 完全重启 DSH；检查 profile YAML 中 `deepseek-api` 是否在 `llm-pi-ai.config.providers` 下，缩进是否正确 |
| 更新插件后 Dock 还是旧样式 | 确认已同步到 profile 的 `node_modules\dsh-bailian-search-toggle\` 并重新加载/重启 DSH；重跑 `install.ps1` 可同步 |
| 新会话空白页看不到控件，聊过一轮才出现 | 这是 v1.1.0 的限制，v1.2.0 已修复。核对安装目录和 profile 副本的 `plugin/package.json` 版本为 `1.2.0`，重跑新版 `install.ps1` 并完全重启 DSH |
| 开启后模型没搜索 | 正常：注入只是提供工具，模型可自行决定不调用。需要最新信息时可在提问中明确要求查证 |
| 关闭后仍能抓网页 | DSH 自带 `web_fetch` 不受本插件控制；本插件只关闭其注入的模型原生搜索 |
| 升级或移动目录后自启失效 | 重新运行安装目录的 `install.ps1`，更新任务与 Node 路径 |
| 首次切官方 API 报错 | 检查 `DEEPSEEK_API_KEY`、余额、模型名 `deepseek-flash` 与官方接口变化；本仓库未消耗真实 Key 做官方上游实测 |
| 页面统计数字很大 | 每次带工具循环都可能重发上下文；统计是整个网关所有请求原始 Token 之和，不等于 Credits，也不代表每次都触发了搜索 |

---

## 10. 卸载与回滚

```powershell
# 先预览
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1 -WhatIf

# 注销任务、停止网关、恢复首次安装前快照、移除同步插件和安装目录
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1

# 保留日志/安装文件
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1 -KeepFiles

# 指定恢复某个备份目录
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1 -RestoreFrom <备份目录>
```

默认恢复 `<安装目录>\backup\install-*\` 中**最早**的快照（首次自动安装前的原始 `cordis.patch.yml` 与 `package.json`）。卸载不会删除 DSH 凭据或你的其他插件。卸载后重启 DSH。

> 如果安装前已手工改过 profile，建议安装前自行留一份备份，并在卸载时用 `-RestoreFrom` 指定你的快照。

---

## 11. 便携包内容与文件说明

zip 解压后为 `bailian-web-search-portable/`：

```text
bailian-web-search-portable/
├── install.ps1                 # 安装/升级入口（根目录副本）
├── uninstall.ps1               # 卸载入口（根目录副本）
├── README.md                   # 包内使用说明
└── payload/
    ├── install.ps1
    ├── uninstall.ps1
    ├── README.md
    ├── server.js               # 无第三方依赖的本地网关
    ├── start-proxy.vbs         # 可迁移的隐藏启动器
    ├── lib/provision.cjs       # 幂等 profile 配置器/CLI
    ├── plugin/
    │   ├── package.json        # DSH 插件元数据（v1.2.0）
    │   ├── cordis.patch.yml    # 插入 DSH bundle
    │   └── lib/
    │       ├── index.js        # 宿主端入口
    │       └── client.js       # React 客户端：开关、ⓘ 图标、用量弹窗、新会话主页桥接层
    └── tests/
        ├── relay.test.cjs      # 网关 14 项测试
        └── provision.test.cjs  # 配置器 8 项测试
```

运行后本机额外生成（不纳入 Git）：`node-path.txt`、`state.json`、`events.log`、`backup\`，以及 DSH profile 中被同步的插件副本。

### 核心设计

- `server.js` 的路由表固定声明两条上游；`appendSearchTool(route, body, enabled)` 是纯函数，关闭时绝不改请求体，开启时按线路与冲突规则追加工具。
- `makeSseObserver(route)` 逐块观察流式 SSE，并从最终响应 usage 归一化输入、输出、缓存、推理与搜索计数；支持非流式 JSON。
- `summarizeReport()` 可从内存/日志文本聚合，按线路、`route/model` 分组，同时兼容 v1.0 没有 `route` 字段的旧日志。
- `client.js` 注册 `conversation.composer.dock` 作为普通对话的 Dock，并注册仅 hero 状态激活的 `conversation.hero.frame` 桥接层；后者仅做定位与 Portal，不替换输入框或原生布局组件。
- 网关只监听本地，控制 API 校验 Origin，只允许 DSH 渲染器或本机回环页面。
- `lib/provision.cjs` 解析并保留无关 YAML 内容，只增补目标 Provider；备份后原子写入。`start-proxy.vbs` 从自身所在目录解析脚本路径、从 `node-path.txt` 读取 Node 路径，不写死用户目录。

---

## 12. 已验证范围与免责声明

### 已验证（本机 Windows + Node.js v24.19.0）

- 百炼 **团队版** `deepseek-v4.1-flash-1214` 经网关真实返回，并实际触发原生 `web_search`；用量与搜索计数写入报告。
- 真实 DSH 请求下切换 ON/OFF 后，`events.log` 中 `injected` / `injectedTool` 相应变化；关闭后不注入。
- Dock 只显示开关和 `ⓘ`；点击后用量弹窗、线路卡片、模型与最近请求展示正常。
- v1.2.0 空白「新会话」主页即时显示：无消息时仅存在一组开关和 `ⓘ`；主页上切换 ON/OFF 成功、ⓘ 可打开完整弹窗、`Esc` 可关闭；测试后恢复原开关状态。原有对话底部 Dock 继续可用。
- 网关单元测试 14/14、配置器单元测试 8/8 通过；便携 zip 在隔离的伪 profile 上执行过安装两次（第二次幂等）及卸载恢复测试。
- 登录自启任务在 Windows 上可启动网关；本地状态接口可用。

### 未实测 / 限制

- **个人版 Token Plan Key**：本机没有个人版 Key，仅依据官方文档确认协议兼容；协议兼容不等于每个模型/账号都已逐项实测。
- **DeepSeek 官方 API 真实上游**：未用你的 `DEEPSEEK_API_KEY` 发起真实请求；只完成官方文档对照与离线测试。首次使用请自行确认 Key、余额与账单。
- 非 Windows 平台：安装脚本与自启基于 PowerShell/Windows 任务计划程序，不适用。
- DSH 版本升级后客户端 API 或 profile 结构可能变化；若插件不加载，请先查看 DSH 日志和 profile 配置，不要盲目删除备份。
- 模型原生搜索的触发由模型决定，不保证每次提问一定搜索；费用规则可能随官方调整，以百炼和 DeepSeek 官方账单/文档为准。

---

## 13. 安全与仓库维护

- 仓库只提交便携 zip、说明与校验文件；`.gitignore` 阻止误提交密钥、日志、运行状态、备份和依赖目录。
- **不要**在 Issue、PR、提交或截图中粘贴 API Key、完整 `events.log`（虽无正文但含使用元数据）、`.credentials.yaml` 或带个人用量数字的截图。
- 发现包哈希不符请勿安装；如怀疑凭据泄露，请立即到百炼/DeepSeek 控制台吊销并轮换相应 Key。
- 本仓库未附带开源许可证文件；未明确授予商业再分发许可。依赖的 DSH 及其插件接口权利归各自权利人，百炼、DeepSeek 官方服务的条款和价格以官方为准。
