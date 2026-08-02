# Compatibility Matrix

**English** | [中文](README.zh-CN.md)

<p align="center"><strong>One skill. Install in 30 seconds. Use in Claude / Codex / Cursor.</strong></p>
<p align="center"><code>compatibility-matrix</code> · MIT · Agent Skills format</p>

---

## Start here

### Install

```powershell
git clone https://github.com/Wanbinyu/skill-compatibility-matrix.git
cd skill-compatibility-matrix
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-compatibility-matrix.git
cd skill-compatibility-matrix
chmod +x scripts/install.sh && ./scripts/install.sh --claude
```

→ `~/.claude/skills/compatibility-matrix/` · **Restart Claude Code**

### Then say (examples)

- *Use the `compatibility-matrix` skill on my current change.*
- Or any phrase matching the triggers in `SKILL.md` frontmatter (EN + ZH).

---

## What this skill is for

Build a consumer blast-radius matrix for an API change. Use when asking who breaks if a field, endpoint, status code, or auth changes; planning migrations; or "/api-compat", "blast radius", "consumer impact", or in Chinese "谁会挂", "影响面", "兼容矩阵", "调用方影响". This is impact analysis, not API style design.

Full workflow (steps, exit criteria, report template): **[`SKILL.md`](SKILL.md)**

> Human docs: EN + [中文](README.zh-CN.md).  
> `SKILL.md` body is English so agents execute consistently.

---

## One skill = one project

- This repo: **only** `compatibility-matrix`
- Bulk packs: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- All solo skills: https://github.com/Wanbinyu?tab=repositories&q=skill-

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-compatibility-matrix
/plugin install compatibility-matrix@compatibility-matrix
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
