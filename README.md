# agent-skills

Skills for [Claude Code](https://claude.com/claude-code).

| Skill | Description |
|---|---|
| [go-review](skills/go-review/SKILL.md) | Review Go changes against an opinionated checklist. Put repo-specific rules in `references/local.md`. |
| [bd-pr](skills/bd-pr/SKILL.md) | Take one `bd` (beads) issue from claimed to an open PR in the current worktree, then close the issue. |
| [no-comments](skills/no-comments/SKILL.md) | Spawn the `comment-sicko` agent, fix accepted findings, and offer encodings for claimed constraints. |
| [unslop](skills/unslop/SKILL.md) | Cut AI tells from any writing. |

## Install

```sh
git clone https://github.com/xkamail/agent-skills.git
cp -R agent-skills/skills/<skill> ~/.claude/skills/
```
