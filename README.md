# dip-skills

A collection of Claude Code skills.

## Layout

Each skill lives in its own folder under `skills/`, with a `SKILL.md` at the root of that folder:

```
skills/
  my-skill/
    SKILL.md
```

## Using these skills

Clone this repo and point Claude Code at the `skills/` folder, or copy an individual skill folder into `~/.claude/skills/` (user-wide) or `.claude/skills/` (project-wide).

## Output styles

Output styles change how Claude responds (voice, length, format) rather than adding task instructions. They live under `output-styles/`. To use one, copy it to `~/.claude/output-styles/` and run `/output-style <name>`.

| Style | Description |
|---|---|
| `ste-concise` | High-signal, low-noise responses based on ASD-STE100 syntax rules. Keeps exact engineering terminology. |
