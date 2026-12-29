# termiknow 设计方案

> 轻量、可自定义、与 Obsidian 共存的终端知识库工具：TUI 卡片墙展示原子笔记摘要，
> 按遗忘曲线调度复习并带随机推荐，vim/nvim 编辑，纯 Markdown 存储。
> 状态：草案 v0.2（2026-12-30），已采纳用户确认的定位。
> 注：默认目录名按用户原文使用 `~/termiknow/`（仓库目录拼写是 `termikonw_niri`，
> 如属笔误只需改配置里的 `vault_root`）。

## 1. 产品定位与核心约定

- **形态**：一个命令 `tkw`，打开后是全屏 TUI——"卡片墙"（Card Wall）。
  每张卡 = 一条原子笔记，卡面显示标题 + 摘要 + 状态；回车进入 nvim 查看/编辑细节。
- **轻量**：vault 就是普通文件夹 + Markdown；索引/状态放隐藏目录 `.tkw/` 的 SQLite，
  可整体删除重建。没有后台守护进程，没有数据库服务，没有网络依赖（AI 功能除外）。
- **可自定义**：`~/.config/tkw/config.toml`（vault 路径、编辑器、卡片布局、摘要长度、
  复习参数、推荐比例、配色）+ 可选 Textual CSS 主题文件。
- **与 Obsidian 共存**：vault 根目录就是 Obsidian 能直接打开的目录；
  `.tkw/` 以点开头，Obsidian 默认不索引；工具不碰 `.obsidian/`；
  frontmatter 与 `[[wikilink]]` 均采用 Obsidian 原生语法。
- **不用 niri 也能用**：TUI 自绘卡片墙，任意终端（alacritty / tmux / ssh）皆可。
  niri 不再是支柱，只保留一个可选增强（见 §7）。tmux、kitty 同样都不需要。

### 默认路径与配置解析顺序

```
--vault <path>  >  $TKW_VAULT  >  config.toml: vault_root + vault  >  ~/termiknow/vault1
```

`~/.config/tkw/config.toml` 示例：

```toml
[vault]
root  = "~/termiknow"   # 可改
vault = "vault1"        # 可改；最终路径 root/vault
editor = ""             # 空则取 $VISUAL/$EDITOR，再退化为 nvim

[wall]
card_columns = "auto"   # auto 按终端宽度自适应，或固定整数
summary_width = 120     # 摘要截断显示宽度（东亚宽字符计 2）
summary_lines = 3

[review]
new_per_day = 10
daily_limit = 100

[recommend]
count = 2               # 卡片墙额外推荐卡数量
near_due_pct   = 40     # 临近到期（R 最低）
stale_pct      = 30     # 久未复习 / 低可提取率
random_pct     = 30     # 纯随机（发现未知）

[ai]
enabled = false
chat_provider = "anthropic"   # anthropic | openai_compat | none
embed_provider = "local"      # local | api | none
```

密钥只从环境变量读（如 `ANTHROPIC_API_KEY`），不写入配置与 vault。

## 2. 需求可行性

| 需求 | 可行性 | 方案 |
|---|---|---|
| TUI 卡片墙显示原子笔记摘要 | 高 | Python + Textual（`uv` 已装）；自适应网格，CJK 宽度由框架处理 |
| 回车进入笔记看细节 | 高 | TUI 挂起（`App.suspend()`）→ 启动 `$EDITOR` 全屏 → 退出后重索引刷新 |
| 符合遗忘曲线 | 高 | FSRS-5 排程（`fsrs` 库），展示每卡当前可提取率 R(t) 与到期状态 |
| 随机推荐 | 高 | 按比例混合"临近到期 / 久未复习 / 纯随机"，按日+会话播种，可"换一批" |
| 树状知识结构 | 高 | frontmatter `parent`（wikilink）+ 派生 children；树视图 |
| 链入链出树状图 | 高 | 解析 `[[...]]` 建图，出链/反链 BFS 深度 1–2 渲染 Unicode 树；全局图交给 Obsidian 或导出 SVG |
| 与 Obsidian 共用 vault | 高 | 见 §6 的兼容约定 |
| vim/nvim 编辑 | 高 | 只需 `$EDITOR`；nvim 插件为可选加分项（M5） |
| AI 检索问答 | 高 | 分块 → FTS5 trigram + 本地 embedding 融合召回 → LLM 带引用作答（后置阶段） |

## 3. 架构

```
┌──────────────── 数据层（唯一事实来源：vault 里的 .md） ───────────────┐
│ ~/termiknow/vault1/                                                  │
│   inbox/  notes/  maps/  templates/                                  │
│   .tkw/index.sqlite  ← 可重建：摘要、链接、全文、chunk、向量          │
│   .tkw/state.sqlite  ← 复习状态、打开记录、每日统计（gitignore）      │
│   .obsidian/         ← Obsidian 自己管理，本工具只读不写              │
└────────────────────────────────┬─────────────────────────────────────┘
                                 │ 读写
┌──────────────────── 核心引擎 tkw（Python 3.12） ─────────────────────┐
│ parse/frontmatter · summary 抽取 · graph(links/tree/ego)             │
│ search(FTS5 + 向量) · srs(FSRS 封装 + 队列) · recommend(加权采样)     │
│ render(树/图) · index(增量 + 文件监听轮询) · config                   │
│ ai/{provider,embed,rag}   （M4，可关闭）                              │
└────────────────────────────────┬─────────────────────────────────────┘
                                 │
┌──────────────────── 界面层 ────┴─────────────────────────────────────┐
│ ui/wall.py   Textual App：卡片墙 / 复习 / 树视图 / 图谱视图 / 搜索     │
│              ├─ 挂起 → $EDITOR 编辑当前卡 → 恢复并刷新                 │
│              └─ 文件监听：外部（Obsidian/nvim）改动自动刷新            │
│ cli.py       tkw [wall|review|tree|graph|search|new|ask|lint|stats]   │
│              所有子命令支持 --json，供脚本 / nvim / 测试使用           │
└──────────────────────────────────────────────────────────────────────┘
```

依赖方向单向：`ui/cli → 核心 → vault`。核心不 import ui，可在无显示器环境测试。
额外 Python 依赖只有 `textual`、`fsrs`（经 `uv tool install` 或 `uv pip` 安装），
AI 功能再加 `fastembed`、`anthropic`/`httpx`（均为可选项）。

## 4. Vault 格式

```
~/termiknow/vault1/
├── inbox/        # 捕获的草稿、AI 生成的待整理卡片
├── notes/        # 原子卡片（主体）
├── maps/         # MOC 主题地图（正文里罗列链接）
├── templates/    # 新建卡片模板（普通 md，frontmatter 占位）
├── .obsidian/    # Obsidian 自动生成，本工具不写
└── .tkw/         # 本工具缓存与状态（可 .gitignore）
```

卡片示例（Obsidian 可无缝读取）：

```markdown
---
title: Paxos 共识算法
summary: 在部分同步模型中，通过多数派两阶段投票在 FLP 限制之外达成共识的安全协议。
parent: "[[distributed-consensus]]"
tags: [consensus, paper]
created: 2026-12-30
type: note            # note | qa
question: ""          # type=qa 时填写正面题面
---

## 要点
在 [[flp-impossibility]] 的限制下……（正文细节）

对比 [[raft|Raft]]，改进 [[multi-paxos]]。
```

- **id = 文件名（不含 `.md`）**：允许中文与 Unicode；禁止 `# ^ [ ] | / \` 和首尾空白。
  重名时 `tkw new` 追加 `-2`。`tkw rename` 会同步更新全库指向它的链接。
- **链接**：`[[id]]`、`[[id|别名]]`、`[[id#小节]]`、`[[id#^block]]` 均解析为指向 `id`。
- **摘要（卡面内容）**：优先 frontmatter `summary`；没有则自动抽取正文第一段
  （去 frontmatter/标题/代码块/图片，`[[id|alias]]`→alias，去 Markdown 标记，
  折叠空白，按 `summary_width` 截断）。摘要写入索引，不自动改 md 文件。
- **结构树**：`parent` 写 Obsidian 链接形式 `"[[id]]"`（解析时也接受裸 `id`），
  单父；多父/主题归类用 `maps/` 的 MOC 笔记。无 `parent` 的为根。
- **复习状态不进 frontmatter**：存 `state.sqlite`，避免与 Obsidian/nvim 编辑冲突：
  - `srs(note_id PK, state, due, stability, difficulty, reps, lapses, last_review)`
  - `opens(note_id, last_opened, open_count)`（只打开不算复习，仅用于推荐权重）
  - `review_log(id, note_id, ts, rating, elapsed_days, stability_after, scheduled_days)`
  - `daily(day, reviewed, new_count)`
- **索引表**（index.sqlite）：`notes(note_id, path, title, summary, parent, tags, type,
  question, created, mtime, hash)`、`links(src, dst, kind, anchor)`、`chunks(...)`、
  `chunks_fts`（FTS5 trigram）、`meta`（schema 版本、embedding 模型名/维度）。
  增量更新：按 `hash` 只重算变化的笔记；每 1.5s 轮询目录 mtime（小库足够轻）。
- 写 md 一律"临时文件 + `os.replace`"；SQLite 用 WAL。

## 5. TUI 设计（核心体验）

### 5.1 卡片墙（默认视图）

```
 termiknow / vault1        2026-12-30 周三        到期 3 · 新卡 2 · 推荐 2      [n]新建 [/]搜索
┌─ 今日到期 ───────────────────┐┌─ 今日到期 ───────────────────┐┌─ 推荐 ───────────────────────┐
│ Paxos 共识算法         ! 过期 ││ Raft 领导者选举        ~ 到期 ││ CAP 定理        随机发现     │
│ 在部分同步模型中，通过多数派 ││ Raft 通过随机化超时与任期号… ││ 分布式系统无法同时满足一致性…│
│ 两阶段投票达成共识的安全协议 ││                              ││ [consensus]  ←2 →4           │
│ [consensus] R=0.62 →3 ←5     ││ [consensus] R=0.78 →2 ←6     ││                              │
└──────────────────────────────┘└──────────────────────────────┘└──────────────────────────────┘
┌─ 推荐 ───────────────────────┐┌─ 今日新卡 ───────────────────┐┌─ 最近编辑 ───────────────────┐
│ ...                          ││ ...                          ││ ...                          │
└──────────────────────────────┘└──────────────────────────────┘└──────────────────────────────┘
```

- **网格**：列数 `auto`（终端宽度 ≥32 列一卡，最多 4 列；窄终端退化为单列列表）。
- **卡面信息**：标题、摘要（≤ `summary_lines` 行，超出以 `…` 截断）、标签、
  `R=可提取率`（FSRS 计算）、`→出链数 ←入链数`。颜色/边框按状态：
  过期红、今日到期黄、学习中青、新卡绿、普通暗色。颜色可被用户 CSS 覆盖。
- **分区（tabs，`Tab`/数字键切换）**：今日到期（按 R 升序/过期程度）、推荐、
  今日新卡、最近编辑、全部（按标题）。`/` 全局搜索过滤。
- **按键**：
  - `hjkl`/方向键移动焦点；`Enter` 在编辑器中打开（挂起 TUI → `$EDITOR` → 恢复后
    重索引并刷新）；`v` 弹出全文预览（只读滚动）；
  - `x` 对当前卡发起一次复习打分（就地弹层显示摘要/答案 → 1–4 打分 → 写 FSRS）；
  - `r` 进入连续复习模式（今日到期队列）；`R` 推荐区"换一批"；
  - `g` 图谱视图、`t` 结构树视图、`n` 新建卡片、`/` 搜索、`o` 切换分区、
    `?` 帮助、`q` 退出。键位可映射在 config 中覆盖（预留）。
- **随机推荐的稳定与刷新**：推荐结果在"当天 + vault 状态"内稳定（种子 = 日期哈希），
  vault 变化或按 `R` 换种；不会每次刷新乱跳。

### 5.2 复习模式

- 队列：到期卡（`due <= now`，按 overdue 降序）+ `new_per_day` 张新卡（随机抽，稳定当天）。
- 界面顺序：题面 → 回忆 → 揭示 → 打分 → 下一张。
  - `type: note`：题面 = 标题 + 标签 +"请回忆其要点/摘要"；`空格`/`Enter` 揭示摘要与正文（可滚动全文）；
  - `type: qa`：题面 = `question`；`空格` 揭示正文答案；
  - 打分 `1 2 3 4` = Again / Hard / Good / Easy，按键下方实时预览"下次间隔"；
    `Esc` 暂停退出，`e` 进入编辑器改当前卡，`s` 跳过。
- FSRS 封装：`srs/review(note_id, rating, now)` → 更新 stability/difficulty/due、
  写 `review_log`、更新 `daily` 统计；参数用库默认，预留自定义。
- 可提取率显示：`R(t) = (1 + t / (9·S))^(−1)`（FSRS-5 公式，展示用），
  新卡显示 `new`。

### 5.3 随机推荐算法（探索与遗忘曲线结合）

候选池 = 所有非"今日到期"、非新卡队列的笔记。按配置比例抽取 `count` 张（不放回）：

1. **临近到期（near_due）**：`due` 在 48h 内，按 `1 − R(t)` 加权（越接近遗忘越靠前）；
2. **久未复习（stale）**：已复习过但 `R(t)` 最低、且距上次复习最久的卡（`R<0.9` 始入池）；
3. **纯随机（random）**：全体候选中均匀抽样——保证冷门、孤立、久不看的卡也有机会出现。

卡片右上角标注推荐原因（即将到期 / 久未复习 / 随机发现）。被推荐的卡若经 `x`/复习模式
打分，走正常 FSRS 流程；仅 `Enter` 打开不算复习，只更新 `opens` 记录（可作后续权重参考）。
扩展（可选）：图谱视图内 `w`"漫游"——随机跳到当前卡的入/出链邻居。

### 5.4 树视图 / 图谱视图 / 搜索（TUI 内图形）

- **树视图**（`t`）：`parent` 层级树，可折叠，`Enter` 打开卡片；孤儿（parent 缺失）归入
  "未归类"。对应 CLI `tkw tree`。
- **图谱视图**（`g`）：当前焦点卡的邻域图，三栏/两栏：
  - 出链树（BFS 深度 2，沿 `[[...]]`），环节点标 `↺`，断链标 `[断链]`；
  - 反链树（沿反向边 BFS 深度 2）；
  - `Enter` 跳转到该节点卡；`h/l` 沿出/入链移动焦点重新居中；`e` 导出 DOT/SVG。
- **搜索**（`/` 或 `tkw search`）：FTS5 trigram（≥3 字子串），<3 字用 `LIKE` 兜底；
  标题命中加权；索引含 embedding 后自动与向量结果 RRF 融合。
- 全局图不做终端布局：用 Obsidian 打开同一 vault 的 Graph View，或 `tkw graph export --format svg`。

### 5.5 CLI（脚本与测试接口，全部支持 `--json`）

```
tkw init [name]                 # 创建 ~/termiknow/<name>/ 骨架
tkw wall                        # 打开 TUI（默认命令）
tkw new "标题" [--type qa] [--parent id] [--summary "..."] [--no-edit]
tkw open <id>                   # 用 $EDITOR 打开（wall 外使用）
tkw tree [--root id] [--depth n]
tkw graph <id> [--dir out|in|both] [--depth 2] [--format tree|json|dot]
tkw backlinks <id>
tkw search "<q>" [--limit n]
tkw review [--limit n]          # 打开 TUI 复习模式（或 --json 输出队列）
tkw lint                        # 断链、孤儿、无摘要、无链接、环、重名
tkw stats                       # 到期分布、连续天数、标签薄弱项
tkw reindex [--force]
tkw ask "<question>" [--save 名称]   # M4
tkw suggest-links / make-cards       # M4
```

## 6. 与 Obsidian 共存约定

- vault 根 = `~/termiknow/vault1/`；Obsidian 直接"打开文件夹作为仓库"即可。
- `.tkw/`、`.obsidian/` 均为点目录，各自只写自己的；本工具不读 `.obsidian/` 配置、
  不改 Obsidian 设置。
- 建议的 Obsidian 设置（写进 README，不改用户实际配置）：
  设置 → 文件与链接 → 使用 `[[Wikilinks]]` 开启；新链接格式 ="尽可能简短"；
  "检测所有文件扩展名"关闭。
- 链接只写 `[[文件名]]` 形式；`parent` 用 `"[[id]]"`（Obsidian 属性中识别为链接，
  图谱可见层级边）。
- 外部修改（Obsidian 或别的编辑器）→ 轮询发现 mtime/hash 变化 → 增量重索引并刷新墙。
- Obsidian 的 Canvas/附件/`.trash` 等：附件原样保留不索引；`.trash` 忽略。
- 已知差异：Obsidian 的 `aliases`、embeds `![[...]]`、标签 `#tag` 正文语法不参与
  本工具建图（只解析 frontmatter `tags`）；正文 `#tag` 可后续兼容。

## 7. niri / 其他终端的作用（降级为可选增强）

- TUI 卡片墙本身在任何终端里运行；推荐布局：niri 里给 workspace `kb` 常驻一个
  alacritty 全屏跑 `tkw wall`，nvim 由其内部挂起打开（同窗口切换），也可配置
  `editor` 指向包装脚本在 niri 新窗口打开 nvim（`alacritty --class tkw-edit -e nvim`），
  用 `open-on-workspace` 规则放到同一 workspace 的相邻列——纯 niri 配置即可，无需
  tkw 适配 niri IPC。
- 原"每张卡一个终端窗口"的 niri 卡片墙如仍想要，作为 M5 可选实验；
  tmux/kitty 无需支持。

## 8. 里程碑

| 阶段 | 内容 | 验收标准（自动化测试为主） |
|---|---|---|
| M0 | `tkw init`（`~/termiknow/vault1` 默认 + 自定义名）、frontmatter 解析、摘要抽取、索引增量、`new/list/reindex`、config | fixture vault 的 `--json` 输出快照一致；改一文件只重算该卡；中文摘要截断宽度正确 |
| M1 | graph/tree/backlinks/lint、search、Unicode 树与邻域图渲染 | 反链/出链/环/断链用例全过；中文 2 字 3 字搜索命中；树输出快照 |
| M2 | **Textual 卡片墙**：分区网格、状态配色、`Enter` 挂起开编辑器并刷新、`v` 预览、`/` 搜索、文件轮询刷新 | Textual `run_test()` 驱动按键：渲染含标题/摘要；打开编辑器用假脚本 `EDITOR=true`；改文件后墙更新 |
| M3 | FSRS 复习：`x` 就地打分、`r` 复习模式、可提取率显示、`state.sqlite`、`stats`；随机推荐算法 | FSRS 调度单元测试（Again 次日见、Good 间隔递增）；推荐比例统计测试（大样本分布符合配置 pct，稳定种子可复现） |
| M4 | AI：provider 抽象、chunk+embedding 索引、`ask`（带引用、`--save` 成卡）、`suggest-links`、`make-cards`、可选摘要生成 | mock provider 测 RRF 与 prompt；真实 API 冒烟手动 |
| M5 | 可选：树/图谱在 TUI 内的交互细节、nvim 插件/`:Tkw`、niri 多窗卡片墙、SVG 导出、主题 CSS 示例 | 手动验收 |

M0–M3 完成即达成用户的核心预期（卡片墙 + 摘要 + 进入编辑 + 遗忘曲线 + 随机推荐 + Obsidian 共存），之后 M4 才引入外部依赖。

## 9. 风险与规避

1. **TUI 复刻 Obsidian 的冲动**：保持"墙 + 复习 + 树/邻域图 + 搜索"四视图，不做富文本/块编辑器，编辑交给 nvim；全局图交给 Obsidian。
2. **Textual 体感/性能**：卡片墙 100–300 张卡不全部渲染，只渲染当前分区页面（分页/虚拟化）；若实测卡顿，退路是 rich + 自管按键循环，UI 层与核心解耦所以影响有限。
3. **随机推荐干扰学习**：推荐区独立于到期队列，不占复习额度；可 `[recommend] count = 0` 彻底关闭。
4. **中文宽度与截断**：Textual 基于 wcwidth；摘要截断必须按显示宽度而非字符数（测试覆盖中文/emoji）。
5. **Obsidian 冲突**：只写 `.tkw/` 与自己的 md 变更；不触碰 `.obsidian/`；SRS 状态不写 frontmatter；外部改动靠 hash 增量而非 mtime 盲信。
6. **AI 隐私与成本**：默认关闭；仅显式命令联网；只发 top-k 片段；本地 embedding。
7. **范围膨胀**：每个里程碑独立可交付；M5 全部为可选项。

## 10. 给 coding agent 的约定

- 先据本文件产出 `SPEC.md`：CLI 命令与 `--json` schema、SQLite DDL、frontmatter 字段规范、按键表、错误码、默认 config。
- 目录：

```
pyproject.toml
src/tkw/{__init__,cli,config,vault,parse,summary,graph,search,srs,recommend,render,index,watch}.py
src/tkw/ui/{app,wall,review,tree,graph_view,search_box,widgets}.py
src/tkw/ai/{base,anthropic,openai_compat,embed,rag}.py     # M4
tests/{fixtures/vault,test_*.py}
```

- 硬约束：核心模块零第三方依赖（仅 stdlib）；ui 依赖 textual；`tkw --json` 输出不含富文本；
  测试不依赖显示器和网络；`uv run pytest` 全绿；M5 之前的代码不需要 niri/tmux/kitty。
- 每个里程碑一个分支/一次评审，先写测试再实现；UI 测试用 Textual 的 `run_test()` pilot。

## 11. 已确认 / 仍可调整的默认值

已确认：新知识库起步（无需迁移）；默认 vault `~/termiknow/vault1/`，名字可改；TUI 卡片墙展示摘要、
进入编辑看细节；遗忘曲线 + 随机推荐；与 Obsidian 共存；vim/nvim 为编辑器。

暂定默认（不反对即按此实现）：
- 卡片文件名用**标题本身**（中文可直接作文件名），slug 非必需；
- TUI 框架用 **Textual**（`uv` 安装），FSRS 用 `fsrs` 库；
- `summary` 无值时自动取首段，不自动改写 md；
- 复习题型以 `note`（整卡回忆）为主，`qa` 可选；
- AI 默认关闭，M4 再定 provider。
