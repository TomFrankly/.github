<!-- If this closes an issue, write "Fixes #<number>" on this line. -->

## What

<!-- The change, in a sentence or two. -->

## Why

<!-- The problem it solves, or the issue it closes. -->

**Invariant:** <!-- What must always be true now, in one sentence: "a group heading never covers the row below it". -->

## Evidence

<!-- Test output. For anything visible, before and after screenshots from a check that ran the app.
For a bug: the test that fails without the fix, with its output before and after. -->

## Checklist

<!-- The agent loop's rules (https://github.com/TomFrankly/skills/blob/main/plugins/agent-loop/skills/agent-loop/SKILL.md), plus this repo's AGENTS.md. Tick each, or say why not. -->

- [ ] Does only what the issue asks; other tuning or cleanup has its own issue.
- [ ] Fixed at the highest rung of the fix ladder that works (shape, type, check, written rule).
- [ ] No history in code: no issue or PR number, old value or old behavior in code, comments,
      test names or UI text.
- [ ] Comments say a non-obvious why in one line (`agent-check --changed main` lists the long ones).
- [ ] No magic numbers: each is named, read from the layout or the CSS, or gone.
- [ ] Tests extend a shared sweep or lint (AGENTS.md names this repo's), or the Evidence says why
      no general check covers this.
- [ ] The tests this relies on run in CI, or the Evidence says which don't and pastes their run.
- [ ] Names fit their scope: no single letters outside a few lines.

## Risk

<!-- What could break, and what needs a close read: dependencies, workflows, publishing. -->

## Prevention

<!-- Only if this fixes something that came up before: which rung of the fix ladder stops it
coming back? If the lesson isn't specific to this repo, link the issue that takes it to the shared
home. Otherwise delete this section. -->
