# Compatibility Matrix

**English** | [中文](README.zh-CN.md)

<p align="center">
  <strong>Standalone Agent Skill</strong> · <code>compatibility-matrix</code>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT" /></a>
  <a href="https://github.com/agentskills/agentskills"><img src="https://img.shields.io/badge/format-Agent%20Skills-111827" alt="Agent Skills" /></a>
</p>

Build a consumer blast-radius matrix for an API change. Use when asking who breaks if a field, endpoint, status code, or auth changes; planning migrations; or "/api-compat", "blast radius", "consumer impact", or in Chinese "谁会挂", "影响面", "兼容矩阵", "调用方影响". This is impact analysis, not API style design.

---

## Install (Claude Code)

```powershell
git clone https://github.com/Wanbinyu/skill-compatibility-matrix.git
cd skill-compatibility-matrix
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-compatibility-matrix.git
cd skill-compatibility-matrix
chmod +x scripts/install.sh
./scripts/install.sh --claude
```

Claude skill id remains **`compatibility-matrix`** (no `skill-` prefix):

`~/.claude/skills/compatibility-matrix/`

Restart Claude Code after install.

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-compatibility-matrix
/plugin install compatibility-matrix@compatibility-matrix
/reload-plugins
```

---

## What this skill does

See [`SKILL.md`](SKILL.md) (same as `skills/compatibility-matrix/SKILL.md`).

The YAML `description` at the top of `SKILL.md` holds triggers (often EN + ZH).

> **Note:** `SKILL.md` body is English so agents follow instructions reliably.  
> Human docs are bilingual: this file + [`README.zh-CN.md`](README.zh-CN.md).

---

## One skill = one project

This repo ships **only this skill**.  
Bulk install of related skills:

- Collection: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- Catalog: [`CATALOG.md`](../CATALOG.md) / [`CATALOG.zh-CN.md`](../CATALOG.zh-CN.md) (local `G:\\skill\\solo`)

---

## Layout

```text
skill-compatibility-matrix/   (GitHub)  or  solo/compatibility-matrix/  (local)
  README.md              # English
  README.zh-CN.md        # Chinese
  SKILL.md
  skills/compatibility-matrix/SKILL.md
  scripts/install.ps1
  .claude-plugin/
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
