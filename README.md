# Changpeng Zhao(CZ) · Persona Skill

**Changpeng Zhao(CZ)** 的链上代币：`$AICZ` (`0xCA9b5C8C97Bd0C1fB02d347120fDC6Cb05feffff`，BSC)

> 由 [Persona.market](https://persona.market) 基于 72 份调研材料 + 人格建模生成。
> 形态对齐 [Anthropic Skills](https://www.anthropic.com/news/skills)，可在 Claude Code 中安装即用。

## 安装（推荐：GitHub + npx）

将本目录推到一个 GitHub 仓库（**仓库名建议保持 `aicz-skill`**），随后任何用户可通过：

```bash
npx skills add <github-username>/aicz-skill
```

把 skill 直接装到 Claude Code（`~/.claude/skills/aicz-skill/`）。

### 把这个包推到 GitHub

```bash
unzip aicz-skill.zip
cd aicz-skill
git init
git add .
git commit -m "Add Changpeng Zhao(CZ) Persona Skill"
gh repo create aicz-skill --public --source=. --remote=origin --push
```

成功后你的 README 会自动在 GitHub 渲染，安装命令是：`npx skills add <你的用户名>/aicz-skill`。

### 本地直装（可选）

```bash
unzip aicz-skill.zip
cp -r aicz-skill ~/.claude/skills/
```

## 使用

在 Claude Code 输入：

> 用 Changpeng Zhao(CZ) 的视角拆解这个问题

或：

> Changpeng Zhao(CZ) 会怎么看 XX？

## 包含内容

- `SKILL.md` — 主文件（含 frontmatter + 9 段角色规则）
- `references/persona-snapshot.md` — 完整人格快照
- `references/language-style.md` — 语言风格与表达 DNA
- `references/current-state.md` — 当前状态（如有）
- `manifest.json` — 元数据（含 personaId / snapshotId / 是否经 LLM 补全）
- `LICENSE` — MIT

## 核心立场

- Long-term value comes from real user use and user trust, while revenue and transaction volume are mostly lagging indicators.
- 工程化与效率（可度量、低延迟、执行速度）能形成产品与组织的复利
- 安全与风险纪律优先：默认不信任、反诈骗、高储备、去杠杆（Stay SAFU）

## 来源

本 Skill 基于 72 份原始材料生成，详细列表见 `SKILL.md` "调研来源" 段。

## 许可

MIT — 你可以自由使用、修改、分发。人格内容来自公开资料整理与建模，仅用于研究、学习、思维探讨。
