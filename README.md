> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/ci-receipt)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/ci-receipt/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 💸 ci-receipt

**Your CI cost $X this month: a GitHub Actions receipt of minutes, waste, flaky jobs and the cheapest fixes. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/ci-receipt)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/ci-receipt?style=social)](https://github.com/milad-ahmd/ci-receipt)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/ci-receipt/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- ci-receipt
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/ci-receipt /tmp/ci-receipt
mkdir -p ~/.claude/skills && cp -r /tmp/ci-receipt/skills/ci-receipt ~/.claude/skills/
```

**Per project:** copy `skills/ci-receipt` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/ci-receipt/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
How much is our GitHub Actions CI costing us per month?
Which of our CI jobs are flaky and how many minutes do re-runs waste?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/ci-receipt/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
