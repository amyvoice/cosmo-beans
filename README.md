# 🪐 Cosmo-Beans（宇宙豆）v2.0 — 长篇科幻创作与编辑守护系统（26年12月23日更新）

> 把散落的灵感、伏笔和设定一颗颗收进罐子，陪你稳稳写完长篇科幻。  
> v2.0 采用专属案头结构：**以 `cosmo-mode` 总控入口按需调阅“构建 · 设计 · 清理 · 提醒”四册手记，辅以 8 条写作罗盘**，既护住文字的情感流淌与长短句呼吸感，又在后台盯紧大纲、人物和世界观不写崩。

---

## ✨ 案头全景图：在哪一步用哪册手记

从上到下、从左到右，正好对应一部长篇从起稿、推演、打磨到维护的完整循环。平时只需用大白话提需求，`cosmo-mode` 会自动匹配一条**创作航线**并只翻阅当前需要的手记；熟手也可以直接点名指令。

| 阶段 | 手记文件 | 内含指令 | 做什么 |
| :--- | :--- | :--- | :--- |
| **入口** | `SKILL.md` | `cosmo-mode` · `cosmo-help` | 识别需求、匹配创作航线、只调阅当下所需手记 |
| **① 构建**（播下种子） | `craft/01-seed.md` | `seed-spine` · `seed-soul` · `seed-world` | 立故事主骨与终局代价、塑防撞脸人物、定世界法则与红线 |
| **② 设计**（推演轨道） | `craft/02-orbit.md` | `orbit-beats` · `orbit-forks` · `orbit-depth` | 排单章场景节拍、探平行剧情分叉、挖深心理与社会隐喻 |
| **③ 清理**（精修剪裁） | `craft/03-polish.md` | `trim-scenes` · `polish-voice` | 先剪注水冗戏，再去 AI 腔、调长短句呼吸感与情感流淌 |
| **④ 提醒**（设定锚点） | `craft/04-anchor.md` | `bean-log` · `ripple-check` · `story-recap` · `craft-note` | 审完收豆记账催更档案、大改前查蝴蝶效应、续写回看、习惯沉淀 |

> 另配 `COMPASS.md`（8 条写作罗盘）：不用手动调用，只在某条准则实际左右了本次建议时，回复末尾会顺手点名。

---

## 🧭 “我想……”速查表

| 我想…… | 可以这样说 / 直接点名 | 实际调阅 |
| :--- | :--- | :--- |
| 只有一个点子，想搭起全书主骨 | “帮我搭故事框架” / `seed-spine` | `craft/01-seed.md` |
| 新建一个不像工具人的鲜活角色 | “帮我塑个角色” / `seed-soul` | `craft/01-seed.md` → `bean-log` |
| 觉得这一章剧情太顺、怕落俗套 | “给我 3 条平行剧情分叉” / `orbit-forks` | `craft/02-orbit.md` |
| 写完一章想体检，不让 AI 乱改文风 | “进入 cosmo-mode，先读档案再审第 8 章” | `trim-scenes` → `polish-voice` → `bean-log` |
| 准备推翻一个重要设定或角色结局 | “改掉 X 会牵动前面哪？” / `ripple-check` | `craft/04-anchor.md` |
| 停笔几周回来，忘了伏笔埋到哪 | “给我一份前情回看” / `story-recap` | `craft/04-anchor.md` |
| 发现 AI 反复犯同一个毛病 | “把这条规矩沉淀进档案” / `craft-note` | `craft/04-anchor.md` |
| 先问问怎么用，暂不开工 | `cosmo-help` + 你的问题 | `SKILL.md` |

---

## 📂 仓库目录

```text
cosmo-beans/
├── SKILL.md                          # 总控入口（cosmo-mode / cosmo-help 与创作航线）
├── COMPASS.md                        # 8 条写作罗盘准则
├── cosmo-beans-all-in-one.md         # 单文件合集版（Cherry Studio 与网页版 AI 专用）
├── craft/                            # 四册按需调阅的案头手记
│   ├── 01-seed.md                    # ① 构建：立主骨 · 塑人物 · 定法则
│   ├── 02-orbit.md                   # ② 设计：排节拍 · 探分叉 · 挖深井
│   ├── 03-polish.md                  # ③ 清理：剪冗戏 · 润语感
│   └── 04-anchor.md                  # ④ 提醒：收豆记账 · 蝴蝶效应 · 回看 · 沉淀
├── templates/                        # 3 份空白设定档案（照着填空即可）
│   ├── 01-大纲与结局节点.md
│   ├── 02-人物小传与性格特点.md
│   └── 03-世界观与名词词典.md
└── examples/
    └── 审稿与设定同步示例.md            # 编辑反馈与【设定同步建议】输出示例
```

---

## 🚀 安装与使用教程（按你用的软件选择）

### 1. OpenAI Codex（Codex CLI）
* **推荐（整包安装为 Skill）**：将整个 `cosmo-beans` 文件夹（含 `SKILL.md`、`COMPASS.md` 与 `craft/`）放进小说项目下的 `.agents/skills/cosmo-beans/`（或全局 `~/.codex/skills/cosmo-beans/`）。启动后直接点名 `cosmo-mode` 或具体子指令即可。
* **备选（`AGENTS.md` 兜底）**：把 `SKILL.md` 第二个 `---` 下的正文粘进小说根目录 `AGENTS.md`，同时把 `COMPASS.md` 和 `craft/` 留在项目文件夹里，工具会按路径调阅。

### 2. Claude Code
将整个 `cosmo-beans` 文件夹放入小说项目下的 `.claude/skills/cosmo-beans/`（全局放 `~/.claude/skills/cosmo-beans/`），打开后用大白话提需求或点名 `cosmo-mode` 即可。

### 3. Cursor / Windsurf / Trae 等编辑器
把 `cosmo-beans` 放进工具对应的 skills 目录（如 `.cursor/skills/cosmo-beans/`）；若使用规则文件机制，则将 `SKILL.md` 正文贴入 `.cursorrules`（或 Rules 设置），并把 `COMPASS.md` 和 `craft/` 留在工作区供按需读取。

### 4. Cherry Studio（桌面端）
> 💡 **最省事做法**：直接下载根目录的 **`cosmo-beans-all-in-one.md`（单文件合集版）**！它已经把 `SKILL.md`、`COMPASS.md` 和四册 `craft/*.md` 全部合并在一起，真正实现**只传 1 个文件**就能用上全套功能。

* **推荐方式（系统提示词 + 附件）**：
  1. 左侧新建助手（如 `Cosmo-Beans 宇宙豆编辑`），把 `cosmo-beans-all-in-one.md` 的正文粘贴到 **“提示词（System Prompt）”** 中保存。
  2. 新开对话时，只需把你填好的 3 份 `templates/*.md` 和待审章节拖进聊天框作附件即可。
* **纯附件方式（不想改助手设置）**：
  直接把 `cosmo-beans-all-in-one.md` 和 3 份设定模板一起作为附件发在首条消息里，并注明“请按 `cosmo-beans-all-in-one.md` 的 `cosmo-mode` 规则执行”。建议每写/审完一章新开一轮对话，规则会更稳定。
* **进阶方式（自动读取最新本地文件）**：
  长篇正文与庞大设定集可导入 **“知识库”**（规则文件仍建议放系统提示词或附件，避免切块漏看细节）；熟悉工具的作者也可以在 `设置 -> MCP 服务器` 中接入本地 `filesystem` MCP，授权读取你的小说文件夹与 `cosmo-beans/`。

### 5. 网页版 AI（DeepSeek / Kimi / ChatGPT / Claude）
无需安装：直接下载 **`cosmo-beans-all-in-one.md`**，把正文贴进 **Projects / GPTs / 智能体系统提示词**，或直接上传这一份合集文件 + 3 份填好的设定模板即可。

---

## 🎨 改成你自己的小说流派

打开 `SKILL.md`（或合集版），只需替换“默认作品基调”里三处 `【可替换：...】` 即可，不用动四册手记；写作中反复遇到的毛病，随时用 `craft-note` 沉淀进你的红线或小传里。

---

## 📄 开源协议

基于 [MIT License](LICENSE) 开源，欢迎自由使用、修改与二次分享。
