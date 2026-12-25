# short-form

A Claude Code skill that makes chat replies short and still easy to follow: notes instead
of prose, with every fact kept.

> "the discipline of setting out the real points concisely will prove an aid to clearer
> thinking."
>
> Winston Churchill, *Brevity* (memo, 1940)

## Install

```bash
git clone https://github.com/roykisluk/ShortForm.git ~/.claude/skills/short-form
```

## Use

- `/short-form` turns it on for the session.
- "full response" rewrites the last reply in full sentences, for when the short one wasn't clear.
- "expand X" explains only that one point in full sentences.
- "stop short form" turns it off.

To have it always on, paste the body of `SKILL.md` into your `~/.claude/CLAUDE.md`.
