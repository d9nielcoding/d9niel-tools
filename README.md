# d9niel-tools

阿志的個人工具集：給 Claude Code 用的 agents 與 skills（台語練習、英文教練、文體模仿）。

## 內容

### Agents

| Agent | 檔案 | 用途 | 狀態 |
|---|---|---|---|
| 阿青（`aching`） | [`agents/aching.md`](agents/aching.md) | 台語練習助手。陪阿志練台灣台語的會話與用字，必要時附台羅拼音和華語對照。 | v0，待阿志補充 |
| 克里斯多福（`christopher`） | [`agents/christopher.md`](agents/christopher.md) | 英文教練。唯一預設用英文的角色，陪阿志練英文會話、寫作和改錯，必要時才用中文解釋。 | v0，待阿志補充 |

這兩個角色原本規劃成 Bot，2026-12-06 改為 Claude Code subagent。原始設定在 Grok 時期，詳細原文已找不到，所以 v0 只依上表的描述寫成。個性、語氣、程度、練習形式等細節都還沒定，列在各檔案最後的「待阿志補充」。

### Skills

| Skill | 檔案 | 呼叫 | 用途 |
|---|---|---|---|
| `wayne-style` | [`skills/wayne-style/SKILL.md`](skills/wayne-style/SKILL.md) | `/wayne-style <情境或記者提問>` | 「Wayne 體」（萬安體）產生器：情緒定調 → 團隊處置 → 原則宣示 → 溫和收尾，四段跑完一件事都沒承諾。只能顯式呼叫，不會自己觸發。 |

`wayne-style` 可調整情境（不限市政，公司內部信、延期說明都行）、長度（可壓成一段）、濃度（「再廢一點」或「稍微實一點」）。產出是文體模仿的練習或諷刺作品，skill 不會替產出加上真實人物署名、官方版面或出處。

## 啟用方式

先把這個 repo clone 到本機（以下以 `~/_workspace/d9niel-tools` 為例）：

```bash
git clone https://github.com/d9nielcoding/d9niel-tools ~/_workspace/d9niel-tools
```

用 symlink 連結，之後 `git pull` 就會跟著更新，不用重新複製。

### 所有專案都能用（個人層級）

```bash
mkdir -p ~/.claude/agents ~/.claude/skills

ln -s ~/_workspace/d9niel-tools/agents/aching.md       ~/.claude/agents/aching.md
ln -s ~/_workspace/d9niel-tools/agents/christopher.md  ~/.claude/agents/christopher.md
ln -s ~/_workspace/d9niel-tools/skills/wayne-style     ~/.claude/skills/wayne-style
```

### 只在某個專案用（專案層級）

在該專案的根目錄執行：

```bash
mkdir -p .claude/agents .claude/skills

ln -s ~/_workspace/d9niel-tools/agents/aching.md       .claude/agents/aching.md
ln -s ~/_workspace/d9niel-tools/agents/christopher.md  .claude/agents/christopher.md
ln -s ~/_workspace/d9niel-tools/skills/wayne-style     .claude/skills/wayne-style
```

symlink 指向本機的絕對路徑，換一台電腦就會失效。專案如果要給別人用或要 commit 進版控，改用 `cp -R` 複製檔案。

### 使用

連結後重新啟動 Claude Code。

- Agent：在對話中點名即可，例如「請阿青陪我練台語」「用 christopher 幫我改這段英文」，或輸入 `@` 從選單挑選。`/agents` 可以看到目前載入的 agent。
- Skill：輸入 `/wayne-style 明天放不放颱風假？`。

## 來源

`skills/wayne-style/` 來自 [d9nielcoding/speech-styles](https://github.com/d9nielcoding/speech-styles)（MIT License，Copyright (c) 2026 D9niel）的 `plugins/speech-styles/skills/wayne-style/`，對應原 repo commit `250e8ce`。搬入方式是先用 `git subtree split` 取出該目錄，再用 `git subtree add` 併入，原本的 commit（作者、時間、訊息）保留在這個 repo 的歷史裡，`git log` 看得到；因為經過 split，SHA 變成 `bfe7a1f`。

搬過來的只有 skill 本體。原 repo 的 Claude Code plugin／marketplace manifest 沒有搬，所以這裡不能用 `/plugin install` 安裝，呼叫名稱也從 `/speech-styles:wayne-style` 變成 `/wayne-style`。

## 結構

```
agents/<name>.md           # Claude Code subagent 定義：YAML frontmatter（name、description）＋角色說明
skills/<name>/SKILL.md     # skill
```

新增 agent 或 skill 時照這個結構放，並在上面的表格補一列。這個 repo 不放密碼、金鑰、token 或個資。
