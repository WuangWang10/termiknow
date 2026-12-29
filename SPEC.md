# termiknow 实现规格书（SPEC）

> 配套 `DESIGN.md` v0.2。本文是实现合同：数据结构、CLI、UI 行为、算法参数、
> 错误码与测试验收。实现与本文冲突时以本文为准；确需偏离时先改本文。

- 命令名：`tkw`　包目录：`src/tkw/`　Python：>= 3.11（当前 3.12.3）
- 运行时依赖：
  - core（不装 UI 也能用）：`pyyaml`
  - `[ui]`：`textual`、`fsrs`
  - `[ai]`：`httpx`、`numpy`、`fastembed`、`anthropic`
  - `[dev]`：`pytest`、`pytest-asyncio`
- 入口：`tkw = tkw.cli:main`；所有命令失败返回非零退出码，`--json` 时 stdout 只有 JSON。
- 测试环境：无显示器、无网络（AI 用 mock provider）。`uv run pytest` 必须全绿。

## 1. 配置与路径

配置解析顺序（高 → 低）：

1. CLI 全局参数 `--vault <path>` / 环境变量 `TKW_VAULT`
2. 配置文件 `$TKW_CONFIG` 或 `$XDG_CONFIG_HOME/tkw/config.toml` 或 `~/.config/tkw/config.toml`
3. 内置默认

```toml
[vault]
root = "~/termiknow"     # 支持 ~ 展开与相对家目录
vault = "vault1"         # 子目录名，可任意改
editor = ""              # 空 → $VISUAL → $EDITOR → "nvim"

[wall]
card_columns = "auto"    # "auto" 或正整数（1..6）
summary_width = 120      # 摘要显示宽度（东亚宽字符计 2）
summary_lines = 3
watch_interval_ms = 1500

[review]
new_per_day = 10
daily_limit = 100

[recommend]
count = 2
near_due_pct = 40
stale_pct = 30
random_pct = 30
near_due_window_hours = 48
stale_r_threshold = 0.9

[ai]
enabled = false
chat_provider = "anthropic"     # anthropic | openai_compat | none
chat_model = ""
embed_provider = "local"        # local | api | none
embed_model = ""
base_url = ""
api_key_env = "ANTHROPIC_API_KEY"
top_k = 6
chunk_max_chars = 300
suggest_threshold = 0.82
```

- 默认 vault = `<root>/<vault>` = `~/termiknow/vault1`。配置缺项取默认值；未知键忽略并告警。
- 密钥只从环境变量读取，禁止写日志、禁止写 `--json` 输出。
- 路径一律 `Path.expanduser().resolve()` 后使用；JSON 中路径用绝对路径字符串。

## 2. Vault 与索引

### 2.1 目录骨架（`tkw init` 创建）

```
<vault>/
├── inbox/  notes/  maps/  templates/
└── .tkw/{index.sqlite, state.sqlite}
```

- **被索引的笔记**：vault 下所有 `*.md`，排除：路径任一段以 `.` 开头（`.tkw` `.obsidian` `.trash`）、
  顶层 `templates/`。非 md 文件（附件等）忽略。
- 目录不存在时，除 `tkw init` 外任何命令报 `VAULT_NOT_FOUND`。
- `tkw init [name]`：`name` 给出则建在 `<root>/<name>`，否则建默认 vault。幂等；已存在则只补齐缺失子目录与模板，不覆盖已有文件；不写配置文件。
- 模板（`templates/note.md`、`templates/qa.md`，init 时若不存在则写入）：

```markdown
---
title: "{{title}}"
summary: ""
parent: ""
tags: []
created: "{{date}}"
type: note
---

## 要点

```

qa 模板同上，`type: qa`、`question: ""`、正文 `## 答案`。

### 2.2 Frontmatter 规范

文件以 `---\n` 开头、下一个独立 `---` 行结束；YAML 用 PyYAML safe_load。无 frontmatter
或解析失败 → 全部字段取默认（解析失败同时记 lint 告警 `bad_frontmatter`，不改文件）。

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| title | str | 文件名 stem | 去首尾空白；空则用 stem |
| summary | str | 自动抽取（§2.4） | 规范化空白后的字符串 |
| parent | str | null | `"[[id]]"` 或裸 `id`；解析出 parent id；空串/null → 无 |
| tags | list[str] | `[]` | 也接受单个 str（按 `,` 分隔）；去空白去 `#` 前缀、去重保序 |
| created | str(date) | 文件 mtime 的本地日期 | YAML date 对象转 ISO 字符串 |
| type | str | `note` | `note` 或 `qa`；其他值按 `note` 处理并告警 `invalid_type` |
| question | str | `""` | qa 的题面；qa 且为空时 lint `missing_question`，复习时题面退化为标题 |

- 未知字段保留不动、忽略不报错。
- **本工具写回 frontmatter 时**（仅 `new`、`rename`、AI 保存）：保留未知键，已知键按上表顺序输出，字符串用双引号 YAML 标量，`tags` 用行内列表 `[a, b]`（空为 `[]`）。不写注释。
- 写任何 md 文件：先写同目录临时文件再 `os.replace`，UTF-8 无 BOM，LF 换行。

### 2.3 id 与文件名

- `id` = 文件名去掉 `.md`，Unicode NFC。比较时先精确匹配；若精确无果且**恰好一个**不区分大小写的匹配，则用之；否则视为不存在。
- `new`/`rename` 生成 id：从标题去掉字符 `\ / : * ? " < > | # ^ [ ]`，控制字符替换为空，空白折叠为单个空格，去首尾空白与点；超 80 个码点截断；空则用 `note-YYYYMMDD-HHMMSS`。
- 冲突（其他笔记已占用该 id，不区分大小写）→ 依次尝试 `id-2`、`id-3`…（`tkw new` 自动选；`tkw rename` 报 `ID_CONFLICT`）。
- 全库 `id` 唯一：扫描后若仍有重复（用户手工放置），lint 报 `duplicate_id`，索引保留路径字典序最小者，其余笔记仍被索引但不参与链接解析（标记 `shadowed`）。

### 2.4 摘要抽取（`summary` 为空时）

按顺序从正文（frontmatter 之后）计算：

1. 删除围栏代码块（含 ``` 与 ~~~）与 HTML 注释 `<!-- -->`；
2. 逐行扫描，跳过空行、ATX 标题行（`^#{1,6}\s`）、纯图片行（`^!\[.*\]\(.*\)$`）、分隔线、表格分隔行；
3. 取第一段连续非空行（遇到空行结束；若首行是列表项，则取连续列表项的全部文字）；
4. 行内清理：`![alt](url)`→删除；`[text](url)`→`text`；`[[id|alias]]`→`alias`；`[[id#a|alias]]`→`alias`；`[[id#a]]`→`id`；`[[id]]`→`id`；HTML 标签删除；去掉行首 `> `、列表标记（`- + * 1.`）、任务框 `[ ] `；去掉强调/删除线/高亮记号 `* _ ~ =` 与行内反引号；`^{...}`/`_{...}` 原样保留文本；
5. 空白折叠为单空格，去首尾；空则 `summary_source = "empty"`，否则 `"auto"`；存库上限 500 码点（超出截断加 `…`）。
- 若 `summary_source = "empty"` 且正文也为空 → lint `no_summary`；只有 auto 截不出内容才算，frontmatter 提供的算有效。
- `summary_source`：`frontmatter`（frontmatter summary 非空且清理后非空）/ `auto` / `empty`。
- **显示宽度**：`display_width(s)` 按 `unicodedata.east_asian_width`（`W`/`F`=2，组合字符 0，其余 1，控制字符 0）；截断函数按宽度截断并以 `…` 结尾（总宽 ≤ 限制）。禁止用 `len(s)` 截断。必须测试：纯中文、中英混排、emoji、组合音标。

### 2.5 链接解析

- 正则：`\[\[([^\[\]\n]+?)\]\]`。内部按第一个 `|` 分左右：左为目标，右为别名；目标再按第一个 `#` 分 `id` 与 `anchor`（anchor 保留原文，可含 `^`）。
- 忽略围栏代码块与行内代码中的 `[[...]]`。`![[...]]`（Obsidian 嵌入）也记为 body 链接（`kind='body'`），但 `![[*.png]]` 这类附件（目标不在笔记表且含扩展名）不计入链接、不报断链。
- 链接目标解析同 id 规则；解析不到则 `links.dst` 存原始目标（NFC 后），出链/反链/断链都基于它；`missing: true` 标记。
- `parent` 字段同时产生一条 `kind='parent'` 的链接（`src=本卡, dst=parent id`）；`parent` 指向不存在 id → lint `broken_parent`，该卡在结构树中按根处理；`parent == 自身` → lint `parent_cycle`。

### 2.6 SQLite DDL

`<vault>/.tkw/index.sqlite`（WAL；每次打开 `PRAGMA foreign_keys=ON`）：

```sql
CREATE TABLE meta (key TEXT PRIMARY KEY, value TEXT NOT NULL);
-- 必需 key：schema_version="1", embedding_model, embedding_dim, last_scan_ns

CREATE TABLE notes (
  note_id TEXT PRIMARY KEY,
  path TEXT NOT NULL UNIQUE,          -- 相对 vault 根，'/' 分隔
  title TEXT NOT NULL,
  summary TEXT NOT NULL,
  summary_source TEXT NOT NULL,       -- frontmatter|auto|empty
  parent TEXT,                        -- 解析后的 parent note_id（原样存，可为缺失 id）
  parent_raw TEXT,                    -- frontmatter 原始值
  tags TEXT NOT NULL,                 -- JSON array
  type TEXT NOT NULL,
  question TEXT NOT NULL,
  created TEXT,                       -- YYYY-MM-DD 或 NULL
  mtime_ns INTEGER NOT NULL,
  size INTEGER NOT NULL,
  hash TEXT NOT NULL,                 -- 文件字节 sha256 hex
  shadowed INTEGER NOT NULL DEFAULT 0 -- 重名时的被遮蔽副本
);

CREATE TABLE links (
  src TEXT NOT NULL, dst TEXT NOT NULL, kind TEXT NOT NULL,  -- body|parent
  anchor TEXT NOT NULL DEFAULT '', raw TEXT NOT NULL,
  PRIMARY KEY (src, dst, kind, anchor)
);
CREATE INDEX idx_links_dst ON links(dst);

CREATE TABLE chunks (
  id INTEGER PRIMARY KEY,
  note_id TEXT NOT NULL, ord INTEGER NOT NULL,
  heading TEXT NOT NULL DEFAULT '', text TEXT NOT NULL, hash TEXT NOT NULL,
  embedding BLOB,                     -- float32 小端，长度 = dim*4；NULL 未索引
  UNIQUE(note_id, ord)
);
CREATE VIRTUAL TABLE chunks_fts USING fts5(
  text, heading, content='chunks', content_rowid='id', tokenize='trigram'
);
-- chunks 的 INSERT/DELETE/UPDATE 触发器同步 chunks_fts（外部内容表标准写法）
```

`<vault>/.tkw/state.sqlite`（WAL）：

```sql
CREATE TABLE meta (key TEXT PRIMARY KEY, value TEXT NOT NULL);  -- schema_version="1"

CREATE TABLE srs (
  note_id TEXT PRIMARY KEY,
  state TEXT NOT NULL DEFAULT 'new',   -- new|learning|review|relearning
  due TEXT,                            -- UTC ISO8601，如 2026-12-30T12:00:00Z；new 为 NULL
  stability REAL, difficulty REAL,
  reps INTEGER NOT NULL DEFAULT 0, lapses INTEGER NOT NULL DEFAULT 0,
  last_review TEXT
);
CREATE TABLE opens (note_id TEXT PRIMARY KEY, last_opened TEXT NOT NULL, open_count INTEGER NOT NULL DEFAULT 0);
CREATE TABLE review_log (
  id INTEGER PRIMARY KEY, note_id TEXT NOT NULL, ts TEXT NOT NULL,
  rating INTEGER NOT NULL, elapsed_days REAL NOT NULL DEFAULT 0,
  stability_after REAL, difficulty_after REAL, scheduled_days REAL
);
CREATE TABLE daily (day TEXT PRIMARY KEY, reviewed INTEGER NOT NULL DEFAULT 0, new_count INTEGER NOT NULL DEFAULT 0, again INTEGER NOT NULL DEFAULT 0);
CREATE TABLE recommend_state (day TEXT PRIMARY KEY, reroll INTEGER NOT NULL DEFAULT 0);
```

- `srs` 行在首次打分时创建；不存在 = 新卡。笔记删除不删 `srs`/`opens`/`review_log`（重建同名卡恢复历史），但所有查询/统计只考虑索引中存在的 note_id。
- 时间：内部用 aware UTC datetime；存储 `YYYY-MM-DDTHH:MM:SSZ`；读取兼容带偏移的 ISO。`day` 用本地时区日期 `YYYY-MM-DD`。

### 2.7 增量同步（`ensure_index()`）

- 每个命令执行前、TUI 每 `watch_interval_ms` 调用一次。流程：
  1. `os.scandir` 递归列 md（规则见 §2.1），对每个文件取 `(mtime_ns, size)`；
  2. 与 `notes` 表比较：未变且存在 → 跳过（不读文件）；变了或新文件 → 读字节、算 sha256；hash 与库中相同 → 只更新 mtime/size；不同 → 重解析该文件（删旧 links/chunks 及 fts 行，按 `body_hash` 复用未变 chunk 的 embedding）；
  3. 库里存在但磁盘消失的 → 删除该 note 及其 links/chunks/fts；
  4. 全量结束后：
     - 重算 `parent` 解析与 `shadowed`（重名组只留路径字典序最小，标记其余 `shadowed=1` 且不建 body links）；
     - 更新 `meta.last_scan_ns`；链接解析依赖全库 id 集合，因此新文件的链接在最后统一解析：做法是先写入原始链接（`raw`/`dst` 采用能解析就解析的规则），scan 末尾对所有 `dst` 不在 notes 里的目标按大小写不敏感唯一匹配修正一次。
- `--force` 全量重解析（仍复用同 hash 的 embedding）。
- 单事务提交；索引 schema 版本不符 → 备份旧文件为 `index.sqlite.bak` 后重建（`state.sqlite` 不重建，只迁移结构）。

### 2.8 分块（给 FTS 与 AI embedding 用）

- 正文按 ATX 标题行（`^#{1,6}\s+`，忽略围栏代码块内）切节；每节 `heading` = 各级标题用 ` / ` 连接（如 `要点 / Paxos`）；无标题的开头部分 heading 为空串。
- 节文本（不含标题行本身）超过 `chunk_max_chars` 时按空行分段贪心打包，单段超长按码点硬切；相邻 chunk 不重叠。`text` 为纯 Markdown 原文去首尾空白；空文本不产生 chunk。
- `ord` 从 0 递增（每个 note 内）。`hash = sha256(heading + "\n" + text)`。

## 3. 复习调度（FSRS）

`srs.py` 封装 `fsrs` 库（PyPI，open-spaced-repetition）。只用本规格定义的包装 API，
库版本升级只改 `srs.py` 内部。若 `fsrs` 未安装：仅 `review`/`grade`/`preview`/`stats`
报 `UI_UNAVAILABLE` 并提示安装 `[ui]`；其余命令正常。

```python
Rating: 1=Again 2=Hard 3=Good 4=Easy;  now: datetime(aware, UTC), 测试可注入
preview(note_id, now) -> {1: Sched, 2: Sched, 3: Sched, 4: Sched}
grade(note_id, rating, now) -> {rating, interval_days, due, stability, difficulty, state, reps, lapses, was_new}
```

- `Sched = {interval_days: float, due: iso8601|None}`。`preview` 不写库。
- `grade`：读取已有 `srs` 行（无则视作新卡）→ 库调度 → 写回 `srs`、追加 `review_log`、更新 `daily`：
  `reviewed += 1`，若 `was_new`（打分前无行或 reps==0）则 `new_count += 1`；`rating == 1` 时 `again += 1`；
  `elapsed_days` = (now − last_review)/86400（新卡 0）；`scheduled_days = interval_days`。
- 可提取率（展示用）：仅 `state in {review, relearning}` 且 `stability > 0` 时
  `R = (1 + elapsed/(9*stability)) ** -1`，`elapsed = max(0, (now - last_review)/86400)`；
  其余（new/learning/无数据）→ `null`。
- **复习队列** `build_queue(now) -> list[Card]`（UI 与 `tkw review --json` 共用）：
  1. 新卡：索引中存在、`srs` 无行或 `state='new'`，按 `note_id` 排序后用种子
     `sha256(f"new|{local_date}|{vault_realpath}")` 做确定性洗牌；取前
     `max(0, new_per_day - daily[今日].new_count)` 张；
  2. 到期卡：`due <= now`，按 `due` 升序（并列按 note_id）；
  3. 队列 = 新卡 + 到期卡，截断到 `max(0, daily_limit - daily[今日].reviewed)`。
- 跳过（skip）不计分、不写库。

## 4. 随机推荐（`recommend.py`）

`suggest(now) -> list[{note_id, reason, score}]`，`reason ∈ near_due|stale|random`。

- 候选池 `pool` = 索引中存在、非到期（`due is null` 或 `due > now`）、且不在今日新卡名单中的笔记，按 note_id 排序。
- 目标数量 `count = config.recommend.count`，按 `near_due_pct/stale_pct/random_pct` 归一化后用最大余数法分配为整数 `n_a, n_b, n_c`（和 = count）。
- 种子 `seed = sha256(f"rec|{local_date}|{reroll}|{fingerprint}")`，`reroll` 取
  `recommend_state[今日]`（默认 0），`fingerprint = sha256("\n".join(f"{id}:{state}:{due or ''}"
  对 srs 表中仍存在的笔记按 id 排序))`。RNG = `random.Random(int(seed[:16], 16))`。
- 类别 A（near_due）：池中 `state in {learning, review, relearning}` 且 `now < due <= now + near_due_window_hours`；
  权重 `1 - R(now)`（R 为 null 时取 0.5）；加权不放回抽样（Efraimidis–Spirakis：
  key = `log(u)/w` 取最大，u 由 RNG 依排序后的 id 顺序生成）。
- 类别 B（stale）：池中 `reps > 0` 且 `R` 非 null 且 `R < stale_r_threshold`；权重 `1 - R`；加权不放回。
- 类别 C（random）：池中剩余项，按 RNG 洗牌后顺序取。
- 跨类去重（A → B → C）；某类候选不足时差额转给 C。`score` 记录权重（C 类为 0）。
- 原因文案：`near_due`→"即将到期"，`stale`→"久未复习"，`random`→"随机发现"。
- `tkw wall` 中按 `R` 使 `recommend_state.reroll += 1`（跨进程持久化）并重算。
- 仅 `Enter` 打开卡片只写 `opens`（`last_opened=now, open_count+=1`），不影响 FSRS；只有打分才进 FSRS。

## 5. 搜索

- 输入 `q`：去首尾空白；空 → 返回空结果。按码点算长度。
- 路径 1（FS）：`len(q) >= 3` 时用 FTS5 trigram：`chunks_fts MATCH ?`，参数为
  `'"' + q.replace('"', '""') + '"'`；取 `bm25(chunks_fts, 1.0, 4.0)`（text, heading 权重）；每笔记取最小 bm25、最佳 chunk。
- 路径 2（短查询或补充标题命中）：`notes.title LIKE '%q%' ESCAPE '\'` 与 `chunks.text LIKE …`
  （转义 `% _ \`）；`len(q) < 3` 时仅走此路径（标题 + chunk 文本），按命中次数与标题优先排序。
- 排序键：标题完全相等（casefold）> 标题包含（casefold）> bm25 升序（短查询用命中次数降序）> note_id。
- `snippet`：最佳 chunk 中首个命中位置（`casefold` 定位，失败用 0）起向前后各扩 20 码点，
  空白折叠，超 `summary_width` 显示宽度截断加 `…`；无命中（纯标题命中）用摘要。
- M4 语义检索：`ask`/`search --semantic on` 时把 FS 排名与向量排名做 RRF：
  `score(note) = Σ_rank ∈ {fs, vec} 1/(60 + rank)`，`vec` 为各 chunk 与查询 embedding 余弦相似度；
  每笔记取最大 chunk 余弦，降序取前 40 笔记。`--semantic auto`：embedding 可配置且存在已索引向量时启用。

## 6. 树与图谱

- **结构树** `tree(root=None, depth=None)`：`parent` 有效指向存在笔记的作为子节点；roots = 无 parent /
  parent 缺失 / 处于环中的笔记（环检测：沿 parent 链，遇自身标记 `cycle`，整环所有节点都作 root，
  彼此不再挂接）。子节点按 `(title casefold 或 id, note_id)` 排序。`root` 指定时只渲染其子树，找不到 `NOTE_NOT_FOUND`。
- **邻域图** `ego(id, dir, depth=2)`：
  - `out` 沿 `links(src=id, kind='body')`（目标缺失也作为叶子，`missing:true`）；`in` 沿
    `links(dst=id, kind='body')`；`both` 返回 `{out: TreeNode, in: TreeNode|null}`（in 的根就是 id）。
  - BFS；节点结构 `{id, title, missing?, flags: [cycle|seen|missing|stranded], children: [...]}`：
    当前路径上已出现 → `cycle`（不展开）；已在本次 BFS 展开过 → `seen`（不展开）；缺失目标 → `missing`。
  - 根节点 `title` 为当前笔记标题；`kind='parent'` 的链接不计入 out/in 树（只走 body 链接）；
    但 `in` 树里可标注 `via_parent: true`（若该笔记的 parent 是当前节点，也算入链——规格：**算入链**，
    即 `in` 的边 = 所有 body 链接 + parent 链接）。
- **渲染**（`render.py`，纯函数，返回行列表）：`├─ ` `└─ ` `│  ` `   `（Unicode，宽度 3 列）；
  标签 = `title`，若 `title != id` 且存在同名歧义无需附加；状态后缀：` [断链]`、` [↺]`、` [已见]`。
  `tree` 与 `graph` 人类可读输出用此渲染；`--format json` 输出结构化树。
- **DOT**：`graph --format dot` 输出 `digraph { rankdir=LR; ... }`，节点 id 与标签转义双引号；
  边按实际链接去重；缺失节点用虚线样式。
- **lint 问题代码**：`broken_link, broken_parent, parent_cycle, duplicate_id, bad_frontmatter,
  invalid_type, missing_question, no_summary, no_links, no_backlinks, bad_title`。

## 7. CLI 契约

全局参数（所有子命令之前）：`--vault PATH`、`--json`、`--no-color`、`--version`、`-h`。
`--json` 时 stdout **仅**一个 JSON 对象：

```json
{"ok": true, "data": <...>, "warnings": [{"code": "...", "message": "..."}]}
{"ok": false, "error": {"code": "NOTE_NOT_FOUND", "message": "笔记不存在: foo", "details": {}}}
```

失败时退出码非 0。退出码表：`0` 成功；`2` 用法错误（argparse）；`3 VAULT_NOT_FOUND`；
`4 NOTE_NOT_FOUND`；`5 INVALID_ID` / `ID_CONFLICT`；`6 INDEX_ERROR`；`7 AI_DISABLED`；
`8 AI_ERROR`；`9 UI_UNAVAILABLE`；`10 BUSY`；`1` 其他未分类错误。
错误 `code` 用大写下划线名，`details` 至少含相关 `note_id`/`path`。

Card 对象（多处复用）：

```json
{"note_id": "Paxos 共识算法", "title": "Paxos 共识算法",
 "summary": "…", "summary_source": "frontmatter",
 "tags": ["consensus"], "type": "note", "question": "",
 "parent": "分布式系统", "created": "2026-12-30",
 "path": "/home/wmj/termiknow/vault1/notes/Paxos 共识算法.md",
 "modified": "2026-12-30T15:00:00Z",
 "links": {"out": 3, "in": 5, "broken_out": 0},
 "srs": {"state": "review", "due": "2026-12-31T00:00:00Z", "stability": 3.2,
         "difficulty": 5.1, "reps": 4, "lapses": 1,
         "retrievability": 0.87, "overdue_hours": 0.0},
 "status": "due"}            // new|learning|relearning|review|due|overdue
```

`status` 规则：srs 无行或 state=new → `new`；`due <= now` 且 `overdue_hours > 24` → `overdue`；
否则 `due <= now` → `due`；其余取 srs.state。

| 命令 | 参数 | 行为 / `data` |
|---|---|---|
| `init [name]` | | §2.1；`data={vault_path, created:[相对路径]}` |
| `new TITLE` | `--type note\|qa` `--parent ID` `--summary S` `--question Q` `--tags a,b` `--dir notes\|inbox`（默认 notes）`--no-edit` `--now ISO` | 按模板创建，父不存在报 `NOTE_NOT_FOUND{which:"parent"}`；除非 `--no-edit` 或 `--json`，否则启动编辑器（同步索引后）。`data={note_id, path, edited: bool}` |
| `open ID` | | 写 `opens`，启动编辑器，退出后增量同步。`data={note_id, path, exit_code}` |
| `path ID` | | 只打印绝对路径（`--json`：`{note_id, path}`） |
| `list` | `--zone all\|due\|new\|recommend\|recent`（all）`--limit 50` `--offset 0` `--now ISO` | `data={items:[Card(+recommend_reason?)], total}`。`due` 按 due 升序；`recent` 按 mtime 降序；`new` = 今日新卡名单；`recommend` 见 §4 |
| `wall` | `--now ISO`（测试用） | 启动 TUI；`textual` 缺失报 `UI_UNAVAILABLE`。`--json` 报用法错误 |
| `review` | `--limit N` `--new N` `--now ISO` | 无 `--json`：启动 TUI 复习模式；`--json`：只输出队列 `{items:[Card], counts:{due,new,total}}`，不写库 |
| `grade ID RATING` | `--now ISO` | 1..4；`data={note_id, ...ReviewResult}`；RATING 越界 → 用法错误 |
| `preview ID` | `--now ISO` | `data={"1":Sched,"2":Sched,"3":Sched,"4":Sched}` |
| `tree` | `--root ID` `--depth N` | `data={roots:[TreeNode]}`；人类输出用 Unicode 树 |
| `graph ID` | `--dir out\|in\|both`（both）`--depth 2` `--format tree\|json\|dot` | `data={root, out, in}`；`tree` 格式人类可读 |
| `backlinks ID` | `--json` | 等价 `graph ID --dir in --format json`；人类输出列出 `title — id` |
| `search Q` | `--limit 20` `--semantic auto\|off\|on` | `data={items:[{note_id,title,score,snippet,matches,source:"fts"|"like"|"rrf"}]}` |
| `lint` | | `data={issues:[{code, note_id?, path?, detail}]}`，按 code, note_id 排序 |
| `stats` | `--now ISO` | `data={total_notes, due_now, new_available, reviewed_today, again_today, streak_days, by_status:{...}, due_forecast:[{day,count}×14], weak_tags:[{tag,reviews,lapses}]}`；`streak_days` = 从今日（或昨日若今日未复习）往前连续 `daily.reviewed>0` 天数；`weak_tags` 取 lapses/reviews 最高前 5（reviews ≥ 3） |
| `rename OLD NEW` | | 改文件名+id，更新全库 md 中指向 OLD 的链接（body `[[OLD|..]]`/`[[OLD#..]]` 与 parent `"[[OLD]]"`/裸值）与 `links`，并把状态表 `srs`、`opens` 中 OLD 的 note_id 迁移为 NEW（`review_log` 保留旧 id 不动）；`NEW` 冲突报 `ID_CONFLICT`。`data={old_id,new_id,path,files_updated,links_updated}` |
| `reindex` | `--force` | `data={notes,added,updated,removed,chunks_rebuilt,embeddings_reused,ms}` |
| `ai index` | `--force` | M4；见 §9 |
| `ask Q` | `--save TITLE` `--limit N` `--semantic auto\|on\|off` | M4；见 §9 |
| `suggest-links` | `--note ID` `--limit 20` | M4 |
| `make-cards ID` | `--count 5` | M4 |

- 人类可读输出格式不在此约束，但不得向 stdout 混入日志（日志走 stderr）。
- 所有写命令在 `--json` 下依然执行副作用（除 `new`/`open` 的启动编辑器行为：`--json` 不启动编辑器）。

## 8. TUI 规格（`ui/`，Textual）

### 8.1 结构与样式

- `tkw wall` 启动 `TkwApp`，四个主视图（`WallView` 默认、`ReviewView`、`TreeView`、`GraphView`）
  与浮层（`PreviewModal`、`GradeModal`、`SearchOverlay`、`HelpOverlay`、`StatsModal`、`NewNoteModal`）。
- 样式：包内 `tkw/ui/wall.tcss`；若 `~/.config/tkw/wall.tcss` 存在则在其后加载覆盖。
  必须给状态类 `.srs-overdue`（红）`.srs-due`（黄）`.srs-learning`（青）`.srs-new`（绿）
  `.srs-normal`（默认暗）与推荐角标 `.rec-near-due` `.rec-stale` `.rec-random` 定义样式。
- 所有视图用 `run_test()` pilot 可测；`--now ISO` 与 `TKW_FAKE_NOW` 环境变量可注入时钟（测试用）。
- 启动与每个视图切换、编辑器返回后都调用 `ensure_index()`；`set_interval(watch_interval_ms)`
  在后台线程执行增量同步，有变更 → 重新计算各分区并刷新界面（保持当前焦点 note_id，
  若该卡被删除则回到第一张）。

### 8.2 卡片墙 `WallView`

- 顶部状态栏：`termiknow / <vault 名>`、本地日期星期、`到期 N · 今日新卡 N · 推荐 N`。
- 分区（tab）：`1 今日到期` `2 推荐` `3 今日新卡` `4 最近编辑` `5 全部`。
  - 到期 = `is_due`（due <= now）按 due 升序；
  - 推荐 = §4 结果，卡右上角显示原因文案；
  - 今日新卡 = 复习队列中的新卡部分（未扣减已展示但未打分）；
  - 最近编辑 = 其余卡片按 mtime 降序取 10（排除前面分区已出现的卡）；
  - 全部 = 所有笔记按 `(title casefold, note_id)` 升序。
  - 分区 2–5 排除前面分区已出现的 note_id（`全部` 除外，含所有）。
- 卡片网格：`card_columns="auto"` 时列数 = `clamp(终端宽度 // 34, 1, 4)`；固定值直接取。每卡最小高度 6 行。
  分区内超出可见卡片的分页显示，footer 示 `第 x/y 页`，`[` `]` 翻页。
- 卡面：第 1 行 `title`（超宽截断）+ 右上角状态角标（`过期`/`到期`/`新卡`/`推荐原因`）；
  接下来 `summary_lines` 行 `summary`（按 `display_width(summary_width)` 与行数截断，末行加 `…`）；
  末行 `[tag1 tag2]  R=0.87  →3 ←5`（R 为 null 显示 `new`；`→` 出链数 `←` 入链数；缺失角标不占位显示 0）。
  边框颜色取 `status` 对应类。
- 焦点：`h j k l` 与方向键在网格内移动；`Enter` 打开编辑器（§8.6）；`v` 预览浮层；
  `x` 打分浮层；`/` 搜索浮层；`n` 新建；`t` 树视图；`g` 图谱视图；`r` 复习模式；`R` 推荐换一批；
  `i` 统计浮层；`Tab`/`Shift+Tab` 切换分区；数字 `1..5` 跳分区；`?` 帮助；`q` 退出。
- 新增笔记后若在 wall：焦点跳到新卡；编辑器返回后重算分区。

### 8.3 打分浮层 `GradeModal`（`x`）

- 显示当前卡：`type=qa` 显示 `question`，否则标题 + 标签；先显示摘要/答案遮罩，`Space` 揭示摘要与全文（可滚动）。
- 揭示后底部显示四个选项及预览间隔：`1 Again (<x>)  2 Hard (<x>)  3 Good (<x>)  4 Easy (<x>)`，
  数据来自 `preview(note_id, now)`；按 1–4 调用 `grade` 并关闭浮层；`Esc` 取消（不写库）。

### 8.4 复习视图 `ReviewView`（`r`）

- 进入时用 `build_queue(now)`，为空显示"今日无到期卡片"并返回。
- 卡片满屏：顶部进度 `3/12 · 剩余到期 5 · 新卡 1`；中部题面（同 §8.3 规则）；
  `Space`/`Enter` 揭示答案全文（可滚动）；揭示后按 `1-4` 打分 → 下一张。
- `e` 编辑当前卡（挂起 → 编辑器 → 返回仍在当前卡未揭示状态，并重新解析其内容）；
  `s` 跳过；`Esc`/`q` 退出复习回卡片墙。队列走完显示结算：`复习 N 张，Again M 张，今日累计 K 张`，任意键返回。
- 本模式内 `1..4` 与单字符命令均在输入焦点不在文本框时生效。

### 8.5 树视图 `TreeView` / 图谱 `GraphView` / 搜索 / 预览

- `TreeView`：Unicode 树（§6）的折叠列表；`j/k` 移动、`l`/`Space` 展开/折叠、`h` 折叠或回父、
  `Enter` 打开编辑器、`Esc` 返回卡片墙；折叠状态按 note_id 记忆于本会话。
- `GraphView`：以焦点卡为中心，`Tab` 切换 `出链`/`反链` 两棵树（默认出链），布局同 §6 渲染；
  `Enter` 对选中节点打开编辑器；`l` 以选中节点为新中心重新加载（current 改名栈，`h` 返回上一中心）；
  `e` 导出 DOT 到临时文件并在 `$EDITOR` 打开；`Esc` 回墙。
- `SearchOverlay`：输入框防抖 150ms 调 §5 搜索；结果列表显示 title + snippet；`Enter` 打开编辑器；
  `Esc` 关闭。
- `PreviewModal`：只读滚动展示全文（简单富文本：标题加粗/着色、`[[...]]` 高亮、代码块等宽）；
  `j/k/PgUp/PgDn` 滚动，`e` 转编辑器，`Esc` 关闭。
- `NewNoteModal`：输入标题，`Ctrl+T` 切换 note/qa，`Enter` 创建并打开编辑器，`Esc` 取消。
- `StatsModal`：展示 `tkw stats` 的内容（文本表格即可）。

### 8.6 编辑器集成

- 命令解析：`shlex.split(editor)` + `[abs_path]`，cwd = vault 根；`stdin/stdout/stderr` 继承终端；
  子进程环境附加 `TKW_CARD=<note_id>`、`TKW_VAULT=<vault>`。
- 在 Textual 中必须用 `with self.app.suspend(): subprocess.run(...)`；返回后 `ensure_index()`、
  刷新当前视图与焦点。
- `open` 命令与 `new --edit` 复用同一函数。

## 9. AI（M4，可选）

- `[ai].enabled = false` 时所有 AI 命令报 `AI_DISABLED`（退出码 7）。provider 检索顺序：
  配置文件 → 内置默认；缺少模型名或密钥环境变量为空 → `AI_DISABLED`，`message` 指明缺哪项。
- `ai/base.py`：`ChatProvider.complete(messages, *, stream=False)`（messages 为
  `[{role: system|user|assistant, content: str}]`；返回完整字符串或 token 迭代器）；
  `Embedder.embed(texts: list[str]) -> list[list[float]]`，属性 `model_name`、`dim`。
  实现：`AnthropicProvider`（Messages API，system 消息单独传）、`OpenAICompatProvider`
  （`POST {base_url}/chat/completions`，SSE 流式）、`LocalEmbedder`（fastembed ONNX，默认模型
  多语言小模型，如 `BAAI/bge-small-zh-v1.5` 或 `intfloat/multilingual-e5-small`，名写配置）。
- `tkw ai index [--force]`：ensure_index；对 `chunks` 中 `embedding IS NULL` 或 hash 变化的
  按 32 条一批 embed，`struct.pack("<f"*dim)` 存 BLOB；`meta.embedding_model/dim` 与当前
  embedder 不一致时：无 `--force` 报 `INDEX_ERROR{message:"embedding 模型变更，请 --force 重建"}`，
  有则清空全部 embedding 重算。`data={total_chunks, embedded, reused, model, dim, ms}`。
- 召回（§5 末段）：top_k 来源笔记，每笔记最多 2 个 chunk，总字符 ≤ 2400。
- `tkw ask Q`：无召回结果 → 直接返回"知识库中未找到相关资料"（不调 LLM）。prompt 系统消息：
  "你是个人知识库助手。仅依据给出的资料回答，使用与问题相同的语言；每个论断后用 [n] 标注来源；
  资料不足时明确说明，不要编造。回答末尾不要罗列资料列表。"；用户消息：`问题：{Q}\n\n资料：\n[1] [[note_id]] 标题 — 小节\n{chunk}\n…`。
  `data={answer, sources:[{n, note_id, title, heading}], saved_note_id?}`；`sources` 由 prompt 中
  实际给出的资料编号映射（不是只留被引用的）。`--save TITLE`：创建 `notes/` 下 type=note 卡片，
  `parent=[[sources[0].note_id]]`（若有），`summary`=答案按 `summary_width` 截断，正文=答案+`\n\n## 来源\n` +
  每个来源 `- [[note_id]]`；`data.saved_note_id` 填充。
- `tkw suggest-links [--note ID] [--limit 20]`：笔记向量 = 标题+摘要 的 embedding（按需计算并缓存在
  `chunks` 之外的内存中；或取现有 chunk embedding 均值，实现自选但需确定性）。两两余弦
  ≥ `suggest_threshold`（排除已有直接链接、parent/child、自身）→ 结果按分数降序
  `{items:[{a, b, score, a_title, b_title}]}`。
- `tkw make-cards ID [--count N]`：读取该笔记全文，要求模型只输出 JSON 数组
  `[{"question": "...", "answer": "...", "summary": "..."}]`（N 条）；解析失败重试 1 次后报
  `AI_ERROR`；每条在 `inbox/` 创建 `type: qa` 卡片，`parent=[[ID]]`，tags 继承该笔记。`data={created:[note_id]}`。

## 10. 测试验收清单

**M0（vault/解析/索引）**
- init 幂等；默认路径 `~/termiknow/vault1`（通过临时 HOME 测试）；自定义 root/vault/`TKW_VAULT`/`--vault` 优先级。
- frontmatter：全部字段、缺失、标量 tags、未知字段保留、坏 YAML 告警。
- 摘要抽取：frontmatter 优先；首段含 wikilink/链接/强调/列表的清理；空正文 → empty；中英混排按显示宽度截断（含 emoji）。
- id 规范化：非法字符去除、冲突 `-2`、中文 id、大小写不敏感唯一匹配。
- 增量：改 1 个文件只重算 1 条 notes 行与对应 links/chunks；删文件清理；只 touch 不重算 chunks；`--force` 全量。
- 分块：多级标题 heading 路径、超长节拆分、围栏代码块内标题不切分。

**M1（图谱/搜索/lint）**
- 出链/反链/断链/`![[...]]`/代码块内忽略/自链接/环；parent 链接计入入链。
- `tree`：多根、`--root`、`--depth`、parent 缺失为根、parent 环。
- `ego`：深度 2、cycle/seen/missing 标记、`--dir out|in|both`、DOT 输出可被 `dot -Tsvg` 解析（有 dot 则测）。
- Unicode 树快照（固定 fixture）。
- 搜索：中文 2 字（LIKE）、3 字（FTS）、英文大小写、标题优先、snippet 截断、无结果。
- lint 全部代码各一例；CLI `--json` 成功/失败外壳一致，退出码表抽查 ≥5 个。

**M2（TUI 卡片墙）**
- `run_test()`：启动后显示所有到期卡标题与摘要；分区数字键/Tab 切换；`h j k l` 焦点移动。
- 卡片状态类名正确（new/due/overdue/learning/normal）。
- `Enter`：注入 `EDITOR` 为记录脚本（写文件改变内容后退出）→ 挂起恢复后墙内容更新（可用 monkeypatch `App.suspend` 为 no-op context 以适配测试）。
- `v` 预览、`/` 搜索回车、`n` 新建、`t`/`g` 视图切换并返回。
- 外部修改文件：手动调 `ensure_index` 后墙刷新；焦点保持。
- 宽度自适应：模拟 80/120/200 列终端列数分别 2/3/4（按 `clamp(w//34,1,4)`）。
- 文本无 `len()` 截断中文断言（卡面行显示宽度 ≤ summary_width+1）。

**M3（复习/推荐）**
- `preview` 四个评分间隔关系：Again < Hard ≤ Good ≤ Easy（新卡与复习卡各测）；不写库。
- `grade`：首次打分创建 srs、reps=1、daily.new_count+1；Again 后 lapses 增加且当日再次到期；`srs.py` 用固定 `now` 验证 due。
- 队列：due 升序、新卡禁超 new_per_day、daily_limit 截断、跳过不写库。
- R 公式与边界（elapsed=0 → 1.0；stability=1, elapsed=9 → 0.5）。
- 推荐：`count=0` 空；确定性（同 now/库两次调用一致）；`R`/reroll 后变化；类别占比大样本（200 个不同日期种子，≥5% 误差内接近配置比例）；池不足时转 random；结果不含到期与新卡。
- 统计卡片状态与 `overdue_hours` 阈值（24h 边界）。
- 复盘视图 `run_test()`：揭示前按 1-4 无效、揭示后打分推进队列、结束后写库正确。

**M4（AI，mock）**
- 分块→mock embedder 写 BLOB、维度校验、模型变更需 `--force`。
- RRF 排序与去重；每笔记 ≤2 块、总字符上限。
- `ask`：mock chat 返回带 `[1]`；sources 映射正确；无资料不调 provider；`--save` 生成卡片字段与链接正确。
- `suggest-links` 阈值与排除规则；`make-cards` JSON 解析失败重试一次后报错。
- `enabled=false` → `AI_DISABLED`。

## 11. 仓库结构与实现约束

```
pyproject.toml
src/tkw/__init__.py  cli.py  config.py  errors.py  vault.py  parse.py  summary.py
         index.py  watch.py  graph.py  search.py  srs.py  recommend.py  render.py  textwidth.py
src/tkw/ui/{app,wall,review,tree,graph_view,modals,widgets,editor}.py  wall.tcss
src/tkw/ai/{base,anthropic,openai_compat,embed,rag}.py
tests/{conftest.py, fixtures/vault/…, test_*.py}
```

- 依赖方向：`ui/ai → cli → 核心`；核心模块（除 `ai/`）不得 import textual、fsrs、httpx、numpy、anthropic。
- 时钟、RNG 种子、cwd 等外部状态全部可注入；禁止模块级副作用（`import tkw` 不读写文件）。
- JSON 输出字段名、顺序（按本文顺序输出即可）、枚举值严格一致；新增字段可加不可改名。
- 每个里程碑一个分支；先补测试再实现；提交前 `uv run pytest` 与 `tkw --json lint` 全绿。
