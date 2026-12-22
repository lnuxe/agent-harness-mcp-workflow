# DSH × MCP 协作工作流（公开脱敏版）

> 说明：本文为公开发布版本，已隐去本机路径与账号、内网域名、网关与 MCP 服务名、模型名称与模型 ID、项目/画布 ID、凭证变量名。
> 结构与流程保持原样，可对照自己环境替换占位符。


更新时间：2026-12-22 ｜ 环境：macOS 本机 ｜ 对象：DSH `web` profile + WorkRally MCP

## 0. 一句话说清楚

DSH 是**工位**：我在这儿思考、写代码、跑命令、动文件、存会话；WorkRally MCP 是**外面的云工厂**：出图、出视频、存媒资、管资产库、查知识库。
两边接上之后，我的打法固定成一句话：**云上批量生产，本机负责算、审、拼、打包**。

## 1. 三个角色，先分清谁管什么

| 角色 | 真身 | 干什么 | 怎么接上的 |
|---|---|---|---|
| 工位 / 大脑 | `deepseek-harness`（本机仓库） | 对话、写代码、跑 bash、读写文件、会话持久化 | 你打开的本机 App，GUI 在 `http://127.0.0.1:3080` |
| 唯一的手 | DSH 的 `ptc` 运行时（`run_code`） | 我只能直接调这一个工具，其它全在它内部 `await tools.xxx(...)` | agent preset 选 `ptc` |
| 云工厂 | WorkRally MCP（插件 `dsh-workrally@0.3.0`） | 生图/生视频/超分/3D、媒资、资产库、知识库、企业额度与成员 | 插件随 DSH 启动自动注册，登录一次就长期可用 |

## 2. DSH 侧的配置（都是真路径）

```
仓库      ~/Desktop/01-AI-Tools-and-Agent/deepseek-harness
profile   ~/.dsh/profiles/web/          (web 界面用这个，另一个是 headless)
主配置     ~/.dsh/profiles/web/cordis.yml
覆盖补丁   ~/.dsh/profiles/web/cordis.patch.yml   ← 真正改东西的地方（764 行）
依赖       ~/.dsh/profiles/web/package.json       ← dsh-workrally@^0.3.0
凭据       ~/.dsh/.credentials.yaml              ← 所有 Key 和 OAuth 令牌都在这儿
技能       ~/.agents/skills/   +   插件自带 skills（见 §5）
```

### 2.1 覆盖补丁里都有什么（口语版）

```yaml
- id: locale          # 界面语言：zh
- id: ui-theme        # 主题：light
- id: agent-preset-registry
  config:
    default: standard
    selectedDefault: ptc     # ★ run_code 这条命就是它给的
- id: llm-pi-ai              # ★ 模型 provider（见 §3）
- id: dsh-workrally          # ★ WorkRally MCP（插件自带，见 §4）
- id: dsh-autoglm            # 手机 Agent MCP（本机 Python 脚本）
- id: dsh-tapd                # TAPD MCP（HTTP 直连）
```

### 2.2 改配置怎么改

- 加/改 MCP：编辑 `cordis.patch.yml` 里的 `insert` 段，或在 profile 下 `pnpm add <包>`。
- 改完要**重启 DSH**才生效（模型与 MCP 都是启动时读的）。
- 备份习惯：目录里能看到 `.bak-20261019-boxai`、`.bak-20261218-autoglm-mcp` 这种自动留档，出问题就回滚它。

## 3. 模型配置（provider 是重点）

补丁里现在的 `llm-pi-ai.providers` 有两个自建网关，都是 OpenAI 兼容协议：

```yaml
gateway-a:                       # 公司 LiteLLM 网关
  apiKeyEnv: <KEY_ENV_VAR>
  api: openai-completions
  baseURL: <GATEWAY_BASE>/v1
  models:
    - <TEXT_MODEL_ID>            # 带 reasoning，纯文本
    - <TEXT_MODEL_ID>          # 文本 + 图片（看图靠它）
    - <TEXT_MODEL_ID>
    - <TEXT_MODEL_ID>

gateway-b:                     # 本机网关
  apiKeyEnv: <KEY_ENV_VAR>
  baseURL: http://127.0.0.1:18080/v1
  defaultContextWindow: 262144
  defaultMaxTokens: 8192
  timeoutMs: 600000
  models: <TEXT_MODEL_ID> / <TEXT_MODEL_ID> / <TEXT_MODEL_ID> ...
```

要点：

1. **Key 不写在 yml 里**，只写 `apiKeyEnv`；真值在 `~/.dsh/.credentials.yaml`（键：`<KEY_ENV_VAR>`、`<KEY_ENV_VAR>`、`<KEY_ENV_VAR>`、`<KEY_ENV_VAR>`、`<KEY_ENV_VAR>`）。
2. **能不能看图取决于模型**：`input` 里带 `image` 的才看得到图。会话中途换模型会重开一轮，之前能看图的模型切到纯文本模型时，`read_image` 会直接报错。
3. 还有一路 `<PHONE_AGENT_MODEL>`（`<PHONE_AGENT_GATEWAY>`），专给手机 Agent 用。


### 3.1 自检：怎么确认「模型清单是从你这份 config 读的」

任何 harness 接网关只认三个面，DSH 的对应关系是：

| 面 | 含义 | DSH 里的位置 |
|---|---|---|
| ① Endpoint | 请求发到哪 | provider 段的 `baseURL` |
| ② 凭证 | 用什么身份 | 同段 `apiKeyEnv`（只写变量名，值在 `.credentials.yaml`） |
| ③ 模型清单 | 选择器里能选哪些 | 同段 `models[]` 数组 |

验证顺序（由浅到深，最后一步才是硬证据）：

```bash
# 1) 网关活着吗
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18080/healthz
curl -s http://127.0.0.1:18080/v1/models | head -c 300

# 2) 列表里有 ≠ 能用：逐个发真请求（防占位/没额度/上游 404）
npm i -g 无必要; node <skill>/scripts/gateway-probe.mjs http://127.0.0.1:18080 <TEXT_MODEL_ID>
```

3) **硬证据**：会话事件里 `provider id` 是你自己的（不是官方）——比 UI 截图可靠。
4) **端到端**：只发一句'你好'不算通过，要跑到 harness 真的执行一次工具调用（多轮）。

DSH 的风险档最低：它依赖的是**自己的插件 schema**，overlay 在**加载时就会校验**，写错直接报，不会静默失效。

### 3.2 版本漂移与回滚

- patch 版本一般不动配置面（静默）；minor 会提示；major 直接重走一遍发现流程，别凭印象打补丁。
- 回滚靠 profile 目录里的自动留档：`.bak-20261019-boxai`、`.bak-20261201-114741-modelrefresh`、`.bak-20261203-140721`、`.bak-20261218-autoglm-mcp`，改坏了就把 `.bak-*` 盖回去再重启。
- 完整方法论见技能 `llm-gateway-injection`（五家 harness 对照 + 各家 references，DSH 那份是 `references/dsh.md`）。

## 4. WorkRally MCP 是怎么挂上来的

它**不是**你手写的 server 配置，而是插件自带的：

```yaml
# ~/.dsh/profiles/web/node_modules/.../dsh-workrally/cordis.patch.yml
# WorkRally MCP 随插件注册：在工作台登录一次，令牌存入 DSH 凭据存储并自动续期。
- insert:
    - id: dsh-workrally
      name: dsh-workrally
      config:
        serverNames: [workrally, workrally1]
```

所以本会话里能直接用的 MCP server 是这三个：

| server | 来源 | 说明 |
|---|---|---|
| `workrally` | 插件 | 主通道，生图/媒资/画布/知识库/企业全套 |
| `workrally1` | 插件 | 同一插件注册的第二个名字 |
| `autoglm` | 本机脚本 `~/Developer/glm/scripts/autoglm_mcp_server.py` | 真机自动化：截图、跑用例、视频缺陷分析 |
| `tapd_mcp_http` | `<TAPD_MCP_URL>` | 取 token 的骚操作：从 `<OTHER_HARNESS>/mcp.json` 读 `X-Tapd-Access-Token` |

**登录态**：`~/.dsh/.credentials.yaml` 里有 `records[].payload` 存着 `clientId / accessToken / refreshToken / expiresAt` —— 这就是 WorkRally 的 OAuth 令牌，过期自动刷。所以**不用每次贴 token**，只在工作台登录一次。

**插件自带 10 个技能**（`lib/skills/index.json`）：`workrally-brand-film-pipeline`、`workrally-batch-image-gen`、`workrally-asset-qc`、`workrally-ref-image-cos-upload`、`workrally-canvas-organizer`、`workrally-game-art-flowchart-example`、`asset-style-selector`、`short-drama-script-authoring`、`agency-ad-preproduction`、`ffmpeg-burn-subtitles-pil`。

**本地缓存**：`~/.dsh/workrally-gallery-v2.json`、`~/.dsh/workrally-tasks-v1.json`。

## 5. WorkRally MCP 工具全景（按家族记）

调用方式统一是 `await tools["mcp__workrally__<工具名>"]({...})`。

| 家族 | 关键工具 | 记忆点 |
|---|---|---|
| 项目 | `project_list / project_detail / project_create / series_*` | **所有素材必须挂一个短番项目**，不指定就找'默认项目' |
| 媒资 | `asset_create / asset_search / asset_detail / asset_update / get_upload_token` | 上传三步：取凭证 → 直传 COS → `asset_create` |
| 画布 | `canvas_manage / canvas_generate_image / canvas_generate_video / canvas_generate_audio / canvas_get_task / canvas_show_image` | 生图生视频前**必须先拉模型列表**；生视频付费，会话首次要确认 |
| 超分 / 3D | `canvas_upscale_config → upscale_image/video`、`canvas_3d_model_list → generate_3d` | 超分模型跟生图模型不是一套，别混填 |
| 提示词 | `canvas_gen_content_model_list → canvas_optimize_prompt` | 产物是**文本**（`output_text`），不是图 |
| 资产库 | `material_manage / role_detail` | 角色/道具/场景树；`role_id` 不带 `_0` 后缀 |
| 场次 | `shotlist_manage / shotlist_model_list / shotlist_generate_* / shotlist_get_result` | 场次批量制作，配置写进 `extra.gen_config` |
| 知识库 | `kb_list / kb_card_list / kb_search / kb_search_batch / kb_raw_create` | 写入是**逐级一问一答**，不许合并提问；载荷只能 `asset_id` 或 `content` |
| 企业 | `corp_member_* / corp_quota_* / corp_app_acl_*` | 写操作必须先确认，`user_id` 原样用 |
| 地址 | `workrally_url(action=build)` | **只能用它生成链接**，自己拼一定错 |

## 6. 两边怎么协作：一条固定的八步流水

```
① 本机准备素材        本地图片先落到磁盘（/tmp 或项目目录），文件名别带怪字符
② 取 COS 凭证          get_upload_token(file_exts=[...])，一次拿多把，一文件一把
③ 直传 COS            python3 /tmp/cos_put.py --secret-id --secret-key --token --bucket --region --key --file
                       （不设 Content-Type；用返回的 file_url 当 asset_url）
④ 当参考图 or 入库     input_images 只认 <CDN_HOST> 或 /s/ 短链；COS 裸域名会被拦
⑤ 提交生成            canvas_generate_image(...) 立即返回 task_ids（fire-and-forget）
⑥ 轮询                canvas_get_task(task_id) 看 state：1 排队 / 2 运行 / 4 成功 / 5 失败 / 6 取消
⑦ 下载 + 质检         asset_detail 拿 /s 短链 → curl -L 落地；PIL 校验完整性；OCR 查水印/文字
⑧ 本机处理 + 归档     调色/裁边/叠中文/拼总览 → 登记 JSON → 进交付包 → 重打 UTF-8 zip
```

### 6.1 为什么这么设计

- **fire-and-forget**：提交不阻塞，所以能一次灌几十个任务，然后并发轮询。
- **本机补齐云端做不到的事**：中文排版、毫米级定位、像素级调色、OCR 复核、打包。AI 出的图里**不许有文字**（它写不对中文），文字一律本机叠。
- **短链当交付**：`<PLATFORM_HOST>/s/<SHORT_ID>` 约 10 小时有效，给人看/下载最方便；本机路径对方不一定能访问。

## 7. 本机工具链（云工厂之外的半边天）

| 工具 | 用途 | 关键坑 |
|---|---|---|
| `python3` + **PIL 13.0.0** | 裁切、拼接、调色、总览图、完整性校验 | 没装 numpy/scipy/cv2；`PingFang.ttc` 打不开，中文用 Hiragino Sans GB |
| Chrome headless | HTML → 毫米级大图截图、超大画布渲染 | `--force-device-scale-factor`；CSS 换算 **1 mm = 4.5 px** |
| macOS Vision（`swiftc` 编的 OCR） | 查画面里有没有文字/水印 | 竖排读不出，相邻字会并成一行 |
| `curl` + COS v5 签名 `cos_put.py` | 本机文件变公网 URL | 签名只签 `host` 头；上传失败先别重取凭证 |
| `sips` / `potrace` | 图片格式、位图转矢量 | potrace 描摹保真度不够，别指望它做插图 |
| 打包脚本 | 预览图 + BOM CSV + UTF-8 zip | `ditto` 不置 UTF-8 标志位 → Windows 乱码，必须用 Python `zipfile` |

## 8. 踩过的坑（照抄能省半天）

1. **`upload_file` 读不到本机路径** —— MCP 跑在隔离环境里。改用 `get_upload_token` + 本地直传（插件技能 `workrally-ref-image-cos-upload` 就是干这个的）。
2. **COS 裸域名不能当参考图** —— `input_images` / `asset_url` 只认 `<CDN_HOST>` 或 `/s/` 短链，`*.myqcloud.com` 直接报安全限制。
3. **凭证里的 `file_url` 才是对的 URL** —— 别自己拿 host 拼。
4. **参考图里带中文标题/图例会被内容过滤拦** —— 报'输入图片敏感'。裁掉标题栏和图例再上传就过（实测有效）。
5. **模型 ID 必须动态拉** —— 每个环境不一样，硬编码必挂。
6. **生视频是付费能力** —— 会话里第一次必须先报参数拿确认，别默认挑贵的、别擅自加时长/条数。
7. **`run_code` 有 120 秒上限** —— 超时的 bash 会被提升成后台 job，用 `job_list` / `job_output` 收；`job_output(wait:true)` 别贴到上限。
8. **`read_image` 依赖模型看图能力** —— 纯文本模型直接报 `does not declare image input`。
9. **`canvas_get_task` 的字段名别猜** —— 状态在 `structuredContent`（`kind/status/progress/media_type/task_ids/assets`）；素材 URL 在 `content` 的 JSON 文本里。
10. **别连续回传大图** —— 会 400 `Request Entity Too Large`。检查图靠指标（OCR、色值、像素统计）而不是反复贴原图。
11. **PIL 写中文的引号问题** —— 生成 Python 脚本时别用 TS 模板串拼 `\n`，用数组 + `String.fromCharCode(10)`。
12. **知识库写操作不可撤销** —— MCP 没有删除工具，写错要去 Web 端删；所以必须逐级确认。

## 9. 新项目起手式（照这个清单走）

```
1) 确认模型能看图（需要 OCR/PIL 判图时）
2) who_am_i 确认登录态；kb_list 确认知识库权限（要用到才查）
3) project_list 找'默认项目' 或 project_create 建项目，拿到 project_id
4) 拉一次 canvas_image_model_list / video_provider_config，把模型 ID 落盘成 JSON
5) 本地素材集中到工作目录，命名统一；要当参考图的先上传拿 file_url
6) 提交任务（分批 ≤4，间隔 sleep）→ 轮询 → 下载 → PIL 校验 → OCR 复核
7) 本机做中文叠加/调色/毫米排版；登记台账 JSON（asset_id + task_id + 短链）
8) 打包：预览图 + BOM CSV + UTF-8 zip（用 skill asset-pack-delivery 的脚本）
```

## 10. 本项目的固定 ID（换环境要重新拉）

```
短番项目  <PROJECT_ID>     (默认项目)
画布      <CANVAS_ID>     (无限画布)
生图模型  <MODEL_ID>  <IMAGE_MODEL_NAME>         (参考图上限 16，分辨率 1K/2K/4K)
备用模型  <MODEL_ID>  <IMAGE_MODEL_NAME>、<MODEL_ID> <IMAGE_MODEL_NAME>、<MODEL_ID> <IMAGE_MODEL_NAME>
平台页面  画布 /toolbox/canvas/<画布ID>；画布管理 /toolbox/canvas-manager；媒资 /resources；
          资产库 /cloud；项目管理 /project；场次 /shot   （链接一律用 workrally_url(action=build) 生成）
```

## 附：三个 MCP 的分工速记

- **workrally**：干活（生成 + 资产 + 知识库）。你不问我我就默认用这个。
- **autoglm**：真机（安卓/iOS 截图、跑巡检用例、录屏缺陷定位）。