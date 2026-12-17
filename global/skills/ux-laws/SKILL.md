---
name: ux-laws
description: Review a screen, dialog, flow or diff against 9 UI/UX laws (Hick, Miller, Von Restorff, Fitts, Jakob, Proximity, Doherty, Peak-End, Aesthetic-Usability) and rank the top fixes. Read-only; stops for approval. Run it before planning or shipping a screen. Type /ux-laws.
---

# UX laws check

Source: "It works. Do they get it?" (Lance Candelaria, team share). Working is the floor; understood is the job.
Read-only. Never edit code or a mock. Stop after the report and wait for the owner.

## Steps

1. **Scope.** Ask once, in one message, only what you can't tell from the request: which screen, dialog or flow (or which diff), and who uses it. If the owner said, don't ask.
2. **Look.** Read the component or mock. Render it if you can (a browser tool, or headless Chrome on a local file). If you can't render, say so and judge from the source.
3. **Ask the nine questions** below. For each, answer `pass`, `fail` or `n/a`, and give evidence: the file and line, or the element on the mock. No verdict without evidence.
4. **Open a law's file only when it fails** (or the owner names it, such as "just Fitts"). The file has the rule, what to look for, the fix and when it doesn't apply. Each file lists L1A defaults: they are starting numbers, not facts from the deck; change them freely.
5. **Report**, in this order:
   - a 9-row table: law, pass / fail / n/a, one line of evidence;
   - **top 3 fixes**, ranked by how much reading or clicking each removes: what it is now, what it becomes;
   - what you could not check.
6. **Stop.** Ask which fixes to make. Do not start.

## The nine questions

| Group | Law | Ask | File |
|---|---|---|---|
| Can they find it? | Hick | Can I cut, hide or search the choices? | `references/hick.md` |
| | Miller | Is it grouped into a few named chunks? | `references/miller.md` |
| | Von Restorff | Does only the thing that needs me stand out? | `references/von-restorff.md` |
| Can they use it? | Fitts | Is the main action big and close? | `references/fitts.md` |
| | Jakob | Does it behave like apps they already use? | `references/jakob.md` |
| | Proximity | Do related things sit together, labelled? | `references/proximity.md` |
| Do they trust it? | Doherty | Under 0.4 s, or a visible "working"? | `references/doherty.md` |
| | Peak-End | Does it end on a clear, real moment? | `references/peak-end.md` |
| | Aesthetic-Usability | Does it look as trustworthy as it works? | `references/aesthetic-usability.md` |

## Rules

- The laws overlap. One fault can fail several (13 columns fails Hick and Miller). Report it once, under the law it fails hardest, and name the others.
- A law that doesn't apply is `n/a`, not `pass`. Say why in a few words.
- Tables: hand the table itself to `table-fixes`. Plain wording and few metrics: `design-for-it-reader` (in the L1A repo). Don't repeat them here.
- Never invent a figure. The only numbers from the deck are in each file's "From the deck" line.
- Don't commit, push or deploy.
