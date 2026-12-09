# claude-skills

Development home for my custom [Claude Code skills](https://code.claude.com/docs/en/skills).
The files in this repo are the tracked source of truth; Claude Code itself reads them from
`~/.claude/skills/`, so a skill goes live by symlinking its folder there:

```bash
ln -s "$(pwd)/skills/init-claude" ~/.claude/skills/init-claude
```

Each `skills/<name>/SKILL.md` becomes the user-level skill `/<name>`, available in every repo. The
frontmatter `description` is what the `/` picker shows. Supporting files (scripts, templates,
references) can live next to `SKILL.md` in the same folder.

## Manual vs. automatic

Commands and skills are the same thing in Claude Code; the difference is only who may trigger them,
set in the frontmatter:

- **manual** — `disable-model-invocation: true`: only runs when I type `/<name>` (a classic "command")
- **auto** — flag omitted: I can type `/<name>`, and Claude may also load it on its own when the
  `description` matches the task

## Skills

| Skill | Trigger | Purpose |
| --- | --- | --- |
| `/init-claude` | manual | Replacement for `/init`: sets up minimal Claude Code memory + git/gh guardrails in a fresh repo (Angular, TS/JS, or any stack via a project-type picker) |
| `/init-llm-wiki <topic>` | manual | Sets up a new LLM-maintained knowledge wiki (Karpathy's LLM-wiki pattern in Open Knowledge Format): researches, proposes structure/source pipelines/skills for approval, then builds the bundle, tooling, CLAUDE.md, README and the `commit`, `capture`, `ingest` and `lint` skills (incl. a mechanical lint script) |
| `/enhance-prompt` | manual | Sharpens a raw prompt into a precise, repo-grounded work order (goal, scope, out-of-scope, verification, explicit assumptions) to paste into a fresh session — without implementing anything |
