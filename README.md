<div align="center">

<img src="assets/showcase/hero-banner.jpg" alt="汇芯 Google Flow 引擎 · 率先适配 Nano Banana 3" width="100%" />

# 汇芯 Google Flow 引擎（huixin-gflow-cli）
### `huixin-gflow-cli` · 核心生产力工具自主可控 × 率先适配 Nano Banana 3（`nano3` / `BELUGA_THINKING_MED`）

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-v1.0.0-C8102E?style=flat-square)](https://agentskills.io)
[![Image Engine](https://img.shields.io/badge/Google%20Flow-Nano%20Banana%203%20(0%E7%A7%AF%E5%88%86)-0F766E?style=flat-square)](#一为什么自研二开-vs-死等上游)
[![Runtime](https://img.shields.io/badge/Runtime-Python%203.12%20%2B%20Playwright-18181B?style=flat-square)](#二新手安装与-cli-一键切换)
[![License](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](LICENSE)

> 🔴 **作者：袁六伟 · 台州汇芯**｜一人 AI 公司创业者，学员 7000+，客户 100+，得到 / 华为分享老师  
> 📮 更多 AI 工具实测与自动化实战，关注 **公众号 / 视频号：袁六伟**

**当前版本 `v1.0.0` · 2026-12-09**（基于上游 `ffroliva/gflow-cli v0.115.0` 二开）· [CHANGELOG](CHANGELOG.md) · [致谢声明](NOTICE)

[痛点与破局](#一为什么自研二开-vs-死等上游) · [快速开始](#二新手安装与-cli-一键切换) · [核心架构与协议](#三底层探测与二开适配架构) · [实测成图](#四nano-banana-3-真跑实测) · [目录与边界](#五目录结构与诚实边界)

</div>

## 新手安装：对话框发一句话，AI 全自动装好（推荐 · 零代码小白友好）

打开 **Antigravity、WorkBuddy、Codex** 等 AI 工具，**不用自己敲任何命令**，直接把下面这段话发进对话框：

```text
帮我安装并接入这个仓库（包括 Skill、gflow CLI 和 MCP 配置），并引导我登录 Google Flow：
https://github.com/sixwei2025/huixin-gflow-cli
```

AI 会自动帮你完成以下全部动作：
1. 拉取仓库并安装本地 `gflow` CLI 与 Skill；
2. 自动把 `gflow` 写入当前工具的 MCP 配置文件（如 `~/.gemini/config/mcp_config.json`）；
3. 唤起浏览器引导你登录 Google 账号并校验 `gflow models` / `gflow credits` 连通性。

> 装完重启一下客户端，就可以直接在对话框说：「用 nano3 帮我画一张 16:9 电影感海报底图」。

<details>
<summary>进阶用户：手动命令行安装方式（点击展开）</summary>

```bash
# 1. 作为 Agent Skill 安装
npx skills add sixwei2025/huixin-gflow-cli

# 2. 作为本地全局 CLI & MCP 引擎安装（推荐，全流程无缝接管）
git clone https://github.com/sixwei2025/huixin-gflow-cli.git
uv tool install --editable ./huixin-gflow-cli --force
gflow auth login --browser chrome
gflow models
```

在 `~/.gemini/config/mcp_config.json` 中加入：

```json
{
  "mcpServers": {
    "gflow": {
      "command": "gflow",
      "args": ["mcp", "run"]
    }
  }
}
```

</details>

---

## 一、为什么自研二开 vs 死等上游

Google Flow 网页端已上线最新旗舰图像模型 **Nano Banana 3**，而原版 `Nano Banana Pro`（`GEM_PIX_2`）已在实时目录中标记 `enabled=False` 并将于 `2026-12-22` 下线。核心生产力工具不能把节奏让位给上游发布排期：

| 维度 | 死等原版上游更新 | 汇芯自研二开版（`huixin-gflow-cli`） |
| :--- | :--- | :--- |
| **Nano Banana 3 支持** | 仅支持到 `nano2.1` / `nano-pro`，传 `nano3` 直接报错 | **率先全链路打通**：支持 `nano3` / `nano-3` / `nano-banana-3` |
| **旧模型下线风险** | `Nano Banana Pro` 即将于 `2026-12-22` 下线，全套封面/视频产线面临断供 | **提前完成切换**：锁定 `paper_volcano` / `BELUGA_THINKING_MED`（0 积分） |
| **代理环境目录探测** | 开启系统代理时 `flow_wire` 直接拒绝直连 | **浏览器实采 `HTrJv`**：通过已登录持久化上下文抓包解析真实模型目录 |
| **现有工作流兼容性** | 需修改所有调用脚本或切换其他付费 API | **原地无感替换**：`uv tool install --editable` 直接接管 `gflow` CLI 与 MCP |

---

## 二、新手安装与 CLI 一键切换

```bash
# 验证模型列表（确认已出现 BELUGA_THINKING_MED / Nano Banana 3）
gflow models

# 使用 Nano Banana 3 生成 16:9 横屏高清图（0 Veo 积分）
gflow image t2i "a clean editorial desk with a matte black laptop and a golden banana sculpture, soft warm studio lighting" \
  --model nano3 --aspect 16:9 -n 1 --json

# 使用 Nano Banana 3 生成 3:4 竖版封面底图
gflow image t2i "cinematic minimalist crimson and obsidian studio background" \
  --model nano3 --aspect 3:4 -n 1 --json
```

---

## 三、底层探测与二开适配架构

![汇芯 Google Flow 引擎二开适配流水线](assets/showcase/pipeline-architecture.jpg)

| 改造层级 | 关键文件 | 核心动作与工程细节 |
| :--- | :--- | :--- |
| **1. 实时目录抓包** | Flow `HTrJv` RPC | 抓取 `flow.google.com` 项目加载时的 `HTrJv` 载荷，确认 Nano Banana 3 家族键为 `paper_volcano`，wire 代号为 `BELUGA_THINKING_MED` |
| **2. 模型枚举与别名** | `src/gflow_cli/api/image.py` | 新增 `Model.BELUGA_THINKING_MED`、10 组友好别名（`nano3` 等）与 `ref_cap=10` |
| **3. 批量参数校验** | `src/gflow_cli/image_batch.py` | 将 `nano3` / `nano-3` / `nano-banana-3` 注册进 `ALLOWED_MODELS` |
| **4. 路由与菜单选择器** | `generation_route.py` / `_mc_common.py` / `_ui_common.py` | 补齐 `IMAGE_WIRE_MODELS`、`IMAGE_MODEL_MENU_MATCHERS` 与 `[role='menuitem']:has-text('Nano Banana 3')` |
| **5. 目录漂移防误报** | `src/gflow_cli/api/model_catalog.py` | 注册 `IMAGE_FAMILY` 与 `upsampler_e` 忽略项，保持 `gflow doctor` 健康通过 |

---

## 四、Nano Banana 3 真跑实测

![Nano Banana 3 实测生成图](assets/showcase/nano3-live-sample.jpg)

> 上图为本仓库二开版实测执行 `gflow image t2i --model nano3 --aspect 16:9 -n 1 --json` 的真实产物：无头模式耗时 **36s**，返回 `model: "BELUGA_THINKING_MED"`，原生分辨率 **`2720×1530`**，消耗 **0 Veo 积分**。

---

## 五、目录结构与诚实边界

```text
huixin-gflow-cli/
├── SKILL.md                   # Agent Skill 标准协议（支持 npx skills add）
├── README.md                  # 项目说明与快速上手
├── CHANGELOG.md               # 版本更新记录
├── LICENSE                    # MIT 开源协议（含原作者与汇芯版权声明）
├── NOTICE                     # 上游 ffroliva/gflow-cli 署名致谢
├── pyproject.toml             # Python 包与 CLI 入口定义
├── assets/showcase/           # 品牌头图、架构图与 Nano Banana 3 实测样张
└── src/gflow_cli/             # 完整 CLI、Playwright 驱动、Direct HTTP 与 MCP 服务源码
```

**诚实边界与上游致谢**：
- 本项目基于 [`ffroliva/gflow-cli`](https://github.com/ffroliva/gflow-cli)（MIT License）二次开发，完整保留并致谢原作者 Flavio Oliva 的底层架构工作（详见 [NOTICE](NOTICE)）。
- 使用本工具需自备可用的 Google Flow 账号与本地登录态（`gflow auth`），并遵守 Google Flow 平台服务条款与每日免费图片配额限制。

---

## 关于作者与汇芯开源生态矩阵

**袁六伟 · 台州汇芯创始人**｜得到 / 华为分享老师 · 多家企业 AI 落地顾问 · 一人 AI 公司实战派  
累计带出实战学员 **7000+**，服务企业商单客户 **100+**（覆盖近 **20** 个行业）。关注微信公众号 / 视频号：**袁六伟**。

| 开源仓库 | 核心定位 | 协议 |
| :--- | :--- | :---: |
| [`sixwei2025/huixin-gflow-cli`](https://github.com/sixwei2025/huixin-gflow-cli) | **汇芯 Google Flow 引擎（本仓库）**：率先适配 Nano Banana 3 的自有生图与视频 CLI/MCP | MIT |
| [`sixwei2025/huixin-video-cover`](https://github.com/sixwei2025/huixin-video-cover) | 汇芯视频封面工坊 v5.0：gflow Nano Banana 双模式生图 × 14 套爆款封面引擎 | MIT |
| [`sixwei2025/hxbaokuan-sync`](https://github.com/sixwei2025/hxbaokuan-sync) | 汇芯爆款桌面端连接器：本地 AI 产出视频/文章零暗号自动归档 | MIT |
| [`sixwei2025/dark-infographic-video-skill`](https://github.com/sixwei2025/dark-infographic-video-skill) | 暗黑数据可视化科普短视频自动化引擎 | MIT |
| [`sixwei2025/3d-map-video-skill`](https://github.com/sixwei2025/3d-map-video-skill) | 3D 地形地球俯冲讲史与商业地理短视频产线 | MIT |
| [`sixwei2025/auto-tutorial-skill`](https://github.com/sixwei2025/auto-tutorial-skill) | 真实软件操作取证与推拉运镜教程视频引擎 | MIT |
| [`sixwei2025/talking-head-video-skill`](https://github.com/sixwei2025/talking-head-video-skill) | 全风格 AI 口播短视频产线全家桶 | MIT |
| [`sixwei2025/wechat-cover-skill`](https://github.com/sixwei2025/wechat-cover-skill) | 微信公众号六套杂志风封面渲染工坊 | MIT |
| [`sixwei2025/workbuddy-wechat-autopilot`](https://github.com/sixwei2025/workbuddy-wechat-autopilot) | 公众号九步全自动写稿、排版、质检与草稿箱投递 | MIT |
| [`sixwei2025/huixin-skills-manager`](https://github.com/sixwei2025/huixin-skills-manager) | 汇芯本地技能管家桌面端（统一管理多 AI 员工 Skill） | MIT |
| [`sixwei2025/local-video-hub`](https://github.com/sixwei2025/local-video-hub) | 本地短视频资产中心（视频版 Obsidian） | MIT |
