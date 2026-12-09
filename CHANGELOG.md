# 更新日志（CHANGELOG）

## [v1.0.0] - 2026-12-09

### 新增与核心改造（基于上游 `ffroliva/gflow-cli v0.115.0` 二开）
- **率先适配 Nano Banana 3（`nano3`）**：通过实测抓取 Google Flow 实时 `HTrJv` 目录，锁定 Nano Banana 3 内部家族键 `paper_volcano` 与 wire 代号 `BELUGA_THINKING_MED`（0 Veo 积分），全面打通 `nano3` / `nano-3` / `nano-banana-3` 别名、批量参数校验、UI 菜单匹配器与直连路由。
- **应对 Nano Banana Pro 下线预警**：在实时目录中观测到 `Nano Banana Pro`（`GEM_PIX_2`）已标记 `enabled=False` 且将于 `2026-12-22` 下线，同步补齐 `upsampler_e` 忽略规则，避免 `gflow doctor` 误报。
- **实测验证**：本机无头模式实测 `gflow image t2i --model nano3 --aspect 16:9` 36 秒成功出图（原生 `2720×1530`）。
- **Agent Skill 原生支持**：新增根目录 `SKILL.md` 与中文标准文档，支持 `npx skills add sixwei2025/huixin-gflow-cli` 一键接入。
