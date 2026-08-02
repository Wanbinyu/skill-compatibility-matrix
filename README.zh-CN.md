# Compatibility Matrix

[English](README.md) | **中文**

<p align="center"><strong>一个 skill · 30 秒安装 · 用于 Claude / Codex / Cursor</strong></p>
<p align="center"><code>compatibility-matrix</code> · MIT · Agent Skills 格式</p>

---

## 先从这里开始

### 安装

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

→ `~/.claude/skills/compatibility-matrix/` · **请重启 Claude Code**

### 然后可以直接说

- 「用 `compatibility-matrix` skill 处理我当前的改动」
- 或匹配 `SKILL.md` 顶部 `description` 里的中英文触发词

---

## 这个 skill 解决什么

Build a consumer blast-radius matrix for an API change. Use when asking who breaks if a field, endpoint, status code, or auth changes; planning migrations; or "/api-compat", "blast radius", "consumer impact", or in Chinese "谁会挂", "影响面", "兼容矩阵", "调用方影响". This is impact analysis, not API style design.

完整流程（步骤、完成标准、报告模板）见：**[`SKILL.md`](SKILL.md)**

> 给人看的文档：本页中文 + [English](README.md)。  
> `SKILL.md` 正文以英文为主，方便 agent 稳定执行。

---

## 一个 skill = 一个项目

- 本仓库：**仅** `compatibility-matrix`
- 整包装：[api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- 全部独立 skill：https://github.com/Wanbinyu?tab=repositories&q=skill-

### 插件

```text
/plugin marketplace add Wanbinyu/skill-compatibility-matrix
/plugin install compatibility-matrix@compatibility-matrix
```

## 许可证

MIT · [Wanbinyu](https://github.com/Wanbinyu)
