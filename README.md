# .github

Default community files for my repositories, and the map of how every repo shares one way of
working with agents.

## The shared setup

Each repo is worked on in the same loop: an issue that states an **invariant** (what must always
be true), a branch, one pull request with evidence, CI, review, and I merge. Agents never merge.
When a mistake comes up a second time, it's fixed at the highest rung of the **fix ladder**: the
code's shape, then a type, then a check, then a written rule. The full rules are the
[`agent-loop` skill](https://github.com/TomFrankly/skills/blob/main/plugins/agent-loop/skills/agent-loop/SKILL.md).

What we learn about working this way lives in two places, never in a copy in each repo:

| Piece | Lives in | Reaches a repo through |
|---|---|---|
| The loop's rules | `agent-loop` skill, [skills](https://github.com/TomFrankly/skills) repo | The Claude Code plugin |
| Process lints (`agent-check`): no history in code, one-line comments, no px sizes in script | `agent-loop` plugin | The edit hook while an agent works; the CI action on each pull request |
| Hooks: what each edit added, no `git stash` | `agent-loop` plugin | The plugin, turned on by the repo's `.claude/settings.json` |
| CI check | `agent-loop` plugin's `action.yml` | One step in the repo's workflow, pinned by commit |
| Issue forms, PR template, CONTRIBUTING, SECURITY | This repo | GitHub uses them for every repo that has none of its own |
| Project board: Todo, In progress, In review, Done; cards move when a PR is linked, ready or merged | One per repo, made by `setup-repo` | Its built-in workflows (turned on in the web UI) |
| Nothing private in a public repo: no private words or personal details in files, commit messages, or issue and PR text (`agent-check private`) | `agent-loop` plugin; the words only in each repo's `PRIVATE_TERMS` secret | The CI action with `private: 'true'`, on pull requests, pushes and issue events |
| Wiring a repo in | `setup-repo` skill | Run once per repo; again to update it |
| The repo's own rules and commands | Its short `AGENTS.md` | Itself |

```mermaid
flowchart LR
  lesson["A lesson in any repo"] --> shared["Shared home: plugin or this repo"]
  shared -->|plugin update| hooks["Hooks and skills, in every repo"]
  shared -->|Renovate bumps the pin| ci["CI check, in every repo"]
  shared -->|GitHub defaults| forms["Issue forms and PR template, in every repo"]
```

Design rules are separate: a design system keeps its own checker.
The shared lints are about how code is written, whatever it draws.

## Why it's built this way

- **One copy of each rule.** Copies drift: a fix to one repo's template never reaches the others.
  Every repo points at the shared piece instead.
- **Checks over written rules.** A rule an agent has to remember costs tokens and still gets
  missed; a hook or a lint can't be forgotten. So each rule says how it's enforced (**Checked
  by**, **Warned by** or **Judgment**), and a judged rule that a tool could decide moves up the
  ladder.
- **Only what a change adds.** In a repo with years of history, a check over the whole tree
  would flood. The CI step fails only on findings a pull request adds and notes warnings on its
  changed lines. `setup-repo` scans the whole tree once and turns what it finds into issues.
- **Public, without private words.** This repo and the plugin are public, so they hold no
  personal paths, hosts or private names. A check that guards against private words reads them
  from a CI secret and a local file, never from the repo.
- **Pinned, then bumped by a person.** Actions are pinned by commit. Renovate opens the pull
  request that moves a pin, and I merge it, so an update never lands unseen.

## A new repo

1. Create it on GitHub. The web form can make it SHA-256; the API and `gh repo create` make
   SHA-1. Match the local repo with `git init --object-format=sha256`.
2. In Claude Code, with the `agent-loop` plugin installed, ask it to set up the repo. The
   `setup-repo` skill opens one pull request with a short `AGENTS.md`, `.claude/settings.json`,
   the CI step and `renovate.json`, asks before it sets the branch ruleset and labels, and opens
   issues for what the first run finds.

## An existing repo

The same skill, on a repo that already has history. It runs `agent-check doctor`, adds only what
is missing, moves general rules out of the repo's `AGENTS.md` to the shared home, and leaves the
repo's own rules there. Old findings become issues, not failures. Run it again whenever `doctor`
shows something missing or behind.

## When the loop improves

1. Notice a lesson: a review comment that comes up twice, a mistake an agent repeats.
2. If it is specific to one repo, it goes in that repo's `AGENTS.md`, or better, a check there.
3. If not, open an issue on the shared home: a lint or hook in the plugin, a line in the
   `agent-loop` skill, or a change to a template here.
4. Once it merges, every repo gets it: templates at once, hooks and skills on the next plugin
   update, and the CI check when Renovate's pin bump is merged.
