# short-form

A Claude Code skill that makes chat replies short and still easy to follow: notes instead
of prose, with every fact kept.

## Install

```bash
git clone https://github.com/roykisluk/ShortForm.git ~/.claude/skills/short-form
```

The repo is private, so you need to be added as a collaborator first.

## Use

- `/short-form` turns it on for the session.
- "full response" rewrites the last reply in full sentences, for when the short one wasn't clear.
- "stop short form" turns it off.

To have it always on, paste the body of `SKILL.md` into your `~/.claude/CLAUDE.md`.
