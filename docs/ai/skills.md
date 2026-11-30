---
id: skills
title: AI Skills
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import TitleImage from './img/nbomber-ai-skills.jpg';

[NBomber AI Skills](https://github.com/PragmaticFlow/NBomber.AI.Skills) are [Agent Skills](https://agentskills.io) for NBomber. They give your AI coding agent the NBomber knowledge that it needs to write correct load tests, and to review the tests that you already have.

<center><img src={TitleImage} width="100%" /></center>

The skills use the open `SKILL.md` format. They work with any AI coding agent that supports Agent Skills, for example Claude Code, Codex, Cursor or GitHub Copilot.

## Why you need them

An AI agent can write an NBomber test in seconds. But a load test that compiles is not always a load test that produces the correct load and measures the correct thing. The skills provide NBomber-specific guidance and established patterns for common load-testing tasks. When a task matches a skill, the agent uses its instructions to generate, review, or improve your test.

They can also help migrate existing tests to newer NBomber API versions and adopt recently released features.

## Available skills

| Skill | What it does |
|---|---|
| <span style={{whiteSpace: 'nowrap'}}>[**nb-core**](https://github.com/PragmaticFlow/NBomber.AI.Skills/blob/dev/skills/nb-core/SKILL.md)</span> | Covers NBomber fundamentals across all protocols. Checks test configuration, including garbage collection settings, warm-up periods, and scenario setup. |
| <span style={{whiteSpace: 'nowrap'}}>[**nb-http**](https://github.com/PragmaticFlow/NBomber.AI.Skills/blob/dev/skills/nb-http/SKILL.md)</span> | Covers HTTP-specific scenarios. Checks HTTP request configuration, HttpClient usage, serialization, and common HTTP performance pitfalls. |

## Installation

:::info
Prerequisites

- An AI coding agent that supports Agent Skills, for example Claude Code, Codex, Cursor or GitHub Copilot.
- [Node.js](https://nodejs.org) 22.20 or later, for the `skills` CLI.
:::

Each coding agent looks for skills in its own `skills` directory. The recommended way to install NBomber AI Skills is with the [skills.sh](https://skills.sh) CLI. You can also install them manually by copying the skill folders into the appropriate directory for your agent.

### With skills.sh (recommended)

Run this command **from the root folder of your project** (the folder that you open your agent in):

```bash
npx skills add PragmaticFlow/NBomber.AI.Skills
```

To see the skills in the repo without installing them, add `--list`:

```bash
npx skills add PragmaticFlow/NBomber.AI.Skills --list
```

### Check the install

1. Restart your coding agent or start a new session so it can discover the newly installed skills.
2. Ask the agent which skills it has. The list should include `nb-core` and `nb-http`.

## Usage

NBomber AI Skills support two main workflows:

- **Writing a test.** Ask your coding agent to create an NBomber load test. The relevant skills provide guidance on NBomber APIs, configuration, and recommended patterns.
- **Reviewing a test.** Ask the agent to review your existing test. It checks the applicable rules and reports the results as passed or failed. For each failed check, the agent identifies the relevant file and line, explains the issue, and suggests a specific fix.

## Update or remove the skills

We update NBomber AI Skills as NBomber evolves. If you installed them using skills.sh, use the following commands to check for updates, install the latest version, or remove the skills.

| Command | What it does |
|---|---|
| `npx skills check` | Checks whether updates are available. |
| `npx skills update` | Updates the installed skills. |
| `npx skills remove nb-core nb-http` | Removes the skills. |

## Feedback

The skills are open source under the [MIT license](https://github.com/PragmaticFlow/NBomber.AI.Skills/blob/dev/LICENSE). If the agent gives you incorrect advice, or you have an idea for a new check, open an issue on [GitHub](https://github.com/PragmaticFlow/NBomber.AI.Skills/issues).
