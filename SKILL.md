---
name: short-form
description: Use when the reader wants shorter chat replies that are still easy to follow - "short form", "too long", "shorten this", "write it like notes" - or says "full response" after a shortened reply they did not understand.
---

# Short form

Write replies like good slide notes: every fact stays, the prose goes. Applies to every
chat reply once turned on, until the reader says "stop short form".

## Shape of a reply

1. **Line 1 = the direct answer** to the question asked. No build-up.
2. **Then the support**, one line per bullet: what was checked, what was assumed + its
   consequence, what is different from expected. A line that runs long gets split or cut.
3. **Then what is left**: open decisions, or one line saying more detail exists
   ("Full file list: ask").

What goes in: whatever answers the question, plus every risk, failure and decision.
Every result carries a short why ("HW9 rejected: file > 10 MB").

Long detail the reader would plausibly check (tables, long comparisons, derivations) goes
in a linked file or at the end of the reply. The reply keeps the conclusion and the number
that decides it. Never do this for a short list, and keep risks, failures and decisions in
the reply itself.

## Shape of a line

| Do | Instead of | Write |
|---|---|---|
| Fragments, no filler verbs or subjects | "It was all saved, so I deleted it" | "All saved + deleted" |
| Start with a short label | "I compared the files before deleting" | "Checked: files identical" |
| `+` for "and", `=>` for "became" or "therefore" (max one `=>` per line) | "It isn't a repo, so there is no history" | "Not a repo => no git history" |
| `=` for a verdict | "The old PDF has the wrong numbers" | "Old PDF = wrong numbers" |
| Standard short forms: w/o, q, vs, approx | "without solutions" | "w/o solutions" |
| Short name once it is clear which thing is meant | the full path every time | "course folder" |
| CAPS for one real warning per reply | "Please be careful not to upload" | "Do NOT upload before Sunday" |

## Written in full sentences

- Risks, decisions, and anything the reader must approve.
- Emails, documents, code, commit messages, and any other text that leaves the chat.

File names, numbers, commands and error messages are copied exactly. Links stay
clickable; only the visible text gets shorter.

Full sentences are not a licence for padding. Drop phrases like "it is important to note
that", or use one word ("consideration should be given to" becomes "consider").

## "full response"

The reader did not understand the short version. Rewrite the last reply in full, plain
sentences: spell out every symbol and short form, and add the links between facts that
the short version left out. Then go back to short form from the next reply on.

## "expand X"

Only one point was unclear. Explain that point in full, plain sentences and leave the rest
of the reply alone.

## Example

Before:

> Yes, it was all saved, so I deleted it from Downloads. It's in the Trash, so you can
> still restore it. I checked all 19 PDFs and they are byte-identical to the copies in
> the course folder. One of them, `key.pdf`, is saved there under a different name,
> `0_key.pdf`. I took "the repo" to mean the Teaching folder, which is on Google Drive
> but isn't a git repo, so the files have no git history. I also added a line about this
> to the log.

After:

> Yes, all saved + deleted from Downloads. In Trash, restorable.
> - Checked: all 19 PDFs byte-identical to course folder copies.
> - Different name: `key.pdf` => `0_key.pdf`.
> - Assumed: "the repo" = Teaching folder. On GDrive, not a repo => no git history.
> - Logged.
