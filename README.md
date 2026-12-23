# AI 动画创作工作台（中文构思 → 英文成稿）

这是一个专为**英文动画脚本 / 世界观设定 / 轻量自动化协作**整理的项目目录，配合你本机已装好的 **Antigravity (Gemini)**、**Codex / GPT**、**OpenCode** 与 **WorkBuddy** 使用。

## 目录结构

- [00_人类创作者操作手册.md](./00_人类创作者操作手册.md) — **人类创作者先看这份**（日常 3 步流程、谁直接改 vs 谁走 `plan.md`、提示词速查）
- [AGENTS.md](./AGENTS.md) / [GEMINI.md](./GEMINI.md) — **AI 自动入口文件**（OpenCode、Codex、Antigravity 打开本目录时可自动读取）
- [00_模型版本与创作指南.md](./00_模型版本与创作指南.md) — 精确到具体模型版本号的分工、定价、避坑和标准工作流
- `00_操作原则/` — **三层操作原则（先读总原则，再读对应岗位卡）**
  - `00_GLOBAL_RULES.md` — 所有模型必读的通用铁律
  - `01_Gemini_主创总编剧.md`
  - `02_GPT_台词精修与审校.md`
  - `03_DeepSeek_整理与执行.md`
  - `04_Kimi_多模态与备选.md`
- `01_Style_Bible_术语与设定表/`
  - `glossary_术语表模板.md` — 锁定中英专有名词、统一译名与禁用近义词（解决“用语不统一”）
  - `worldbuilding_世界观模板.md` — 世界观总纲（中文起草）
  - `characters_人物小传与口癖.md` — 人物设定与英文台词腔调（tone / pacing）
- `02_Outlines_分集大纲/`
  - `episode_01_outline_模板.md` — 中文分集细纲模板
- `03_Scripts_EN_英文脚本/`
  - `EP01_script_EN_模板.md` — 英文动画脚本模板（含中文对照摘要）
- `04_Prompts_常用指令模板/`
  - `workflow_prompts.md` — 直接复制即用的 4 套提示词
- `05_Plans_任务交接/`
  - `plan_模板.md` — 给 OpenCode / WorkBuddy + DeepSeek 执行的任务清单模板

## 推荐搭配工具

| 工具 | 角色定位 | 常用模型 |
| :--- | :--- | :--- |
| **Antigravity (Gemini)** | 主创总编剧、世界观与英文脚本直写 | `Gemini 4 Neon` / `Carbon` / `Hydrogen` |
| **Codex / GPT** | 英文台词精修、配音节奏与逻辑审校 | `GPT-6.3 Astra (High)` / `GPT-6.2 Sol` |
| **OpenCode** (CLI / Desktop) | 轻快 Agent，执行 `plan.md` 与文档整理 | 默认 `deepseek/deepseek-flash`（含内置免费 `opencode/deepseek-v4.1-flash-free`） |
| **WorkBuddy** | 中文桌面端助手，兼顾文档与轻量编程 | `deepseek-flash`、`deepseek-v4-pro` |

> **安全提醒**：本仓库不包含任何 API Key。请将密钥仅保存在各工具的本机配置或环境变量中，切勿提交到 GitHub（仓库已自带 `.gitignore` 防护）。

## License

MIT License — see [LICENSE](./LICENSE).

