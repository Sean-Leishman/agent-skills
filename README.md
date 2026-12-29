# Agent Skills

A collection of 29 skills for coding agents. Use them to design an interface, stress-test a plan, review a diff, write tests, or hand a task over to a fresh session.

| Start with | What it does |
| --- | --- |
| [grilling](grilling/SKILL.md) | Work through the decisions in a proposal with the user |
| [codebase-design](codebase-design/SKILL.md) | Design small interfaces with useful behaviour behind them |
| [tdd](tdd/SKILL.md) | Build through the public interface, one behaviour at a time |
| [review-change](review-change/SKILL.md) | Review a diff against the spec and the project's standards |
| [playbook](playbook/SKILL.md) | Choose a workflow for a bug, feature, refactor, or investigation |

## Install

Clone the collection and link the skill you want. This example uses the shared user skills directory read by Codex, OpenCode, and Pi.

```sh
git clone https://github.com/Sean-Leishman/agent-skills.git "$HOME/agent-skills"
mkdir -p "$HOME/.agents/skills"
ln -sT "$HOME/agent-skills/grilling" "$HOME/.agents/skills/grilling"
```

Link additional skill folders the same way. For Claude Code use `~/.claude/skills` as the destination. For other agents, use their skill directory or ask the agent to read a specific `SKILL.md`. Keep the full clone so sibling skills, templates, licenses, and [reviewers.md](reviewers.md) remain available. Start a new session after adding skills.

Some workflows assume an Obsidian vault with the structure described in the skill. `lanes` uses Brotty, `decide` uses its board, and `mermaid` uses `mermaid-ascii`. Review workflows may use an independent agent. Codex invocation policies live alongside the skills that are intended for manual use.

## Attribution

Upstream notices accompany the material from [Matt Pocock](LICENSE-mattpocock-skills), [pstack](LICENSE-pstack), [tstack](LICENSE-tstack), and [Brotty](LICENSE-brotty). Individual skills credit the workflows they draw on. These notices apply to their respective upstream material.
