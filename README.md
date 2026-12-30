# Agent Skills

Reusable `SKILL.md`-based agent skills for Codex, GitHub Copilot, and compatible coding agents.

## Skills

- `copilot-sdk`: Guidance for building production Node.js/TypeScript apps with GitHub Copilot SDK v1.0+ using official GA docs and installed SDK types.
- `grill-me`: Stress-test an idea, decision, or plan through rounds of questions and recommendations.
- `karpathy-coding-guardrails`: Behavioral guardrails for grounded decisions, minimal but complete changes, preservation of unrelated work, and evidence-backed verification.
- `lead-engineering-team`: Coordinate software work at the requested stage and delegate based on risk.
- `openai-agents-js`: Guidance for building, reviewing, debugging, and documenting OpenAI Agents SDK JavaScript/TypeScript apps using `@openai/agents`.

## Install

Clone this repository, then install one skill into your local agent skills directory:

```bash
./scripts/install.sh openai-agents-js
```

By default, the installer writes to `~/.agents/skills`. To install into a different skills directory:

```bash
AGENT_SKILLS_HOME="$HOME/.codex/skills" ./scripts/install.sh copilot-sdk
```

Install every skill in this repository:

```bash
./scripts/install.sh --all
```

## Grill Me

Install the skill with `./scripts/install.sh grill-me`. In Codex, invoke it explicitly with a prompt like this one.

```text
Use $grill-me to interview me about my migration plan.
```

The interview ends when you confirm the summary. Implementation requires a separate request. See the [skill](skills/grill-me/SKILL.md) for the original source and [MIT license](skills/grill-me/LICENSE).

## Lead engineering workflow

Install the complete workflow into your Codex skills directory:

```bash
AGENT_SKILLS_HOME="$HOME/.codex/skills" ./scripts/install.sh lead-engineering-team
```

Invoke it with a software task and the stage you want to complete:

```text
Use $lead-engineering-team to implement this change.
```

The main conversation acts as Lead and can complete well-defined, low-risk changes directly when they are easy to verify and reverse. Independent code review is required for changes to shared contracts, broad changes to external behavior, changes that are hard to reverse, unresolved correctness questions, or an explicit request for independent review.

Lead delegates clarification, planning, plan review, and implementation as needed. An optional Code Analyst investigates concrete design questions when needed or explicitly requested. Requests to first confirm understanding, only plan, or only review stop at that stage.

The skill includes all six role definitions, general testing principles, and UI metadata. Installation copies them together without registering native agent roles or changing your agent configuration. If the environment does not expose a matching native role, Lead reads the bundled TOML and passes its complete `developer_instructions` to a general subagent. An environment with subagent support is required for independent review; the skill reports the limitation when that support is unavailable.

The workflow and testing principles are a personal trial, not a shared team policy. Follow the current project's instructions and testing conventions.

## Validate

Run the repository validation script before committing skill changes:

```bash
./scripts/validate.sh
```

The validator checks that each skill has a `SKILL.md`, required frontmatter fields, and no broken direct `references/*.md` links from `SKILL.md`.
