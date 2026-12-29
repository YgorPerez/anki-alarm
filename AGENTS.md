# anki-alarm

Read `docs/spec.md` first: it holds the product decisions. Vocabulary is in
`GLOSSARY.md`, decisions in `docs/adr/` (how skills read both: `docs/agents/domain.md`).

## Issue tracker

GitHub Issues in `YgorPerez/anki-alarm`, through `gh`. Always use the YgorPerez account:

```bash
export GH_TOKEN=$(gh auth token --user YgorPerez)
```

`git push`/`fetch` in this repo are pinned to YgorPerez by a local credential helper.

Before claiming, creating or resolving a ticket, read `docs/agents/issue-tracker.md`: it has the map,
blocking and the query for the next ticket. The session's first write is the claim
(`gh issue edit <n> --add-assignee @me`).

## Flow

The `mattpocock-skills` and `impeccable` plugins are enabled in `.claude/settings.json`. If a
session can't load plugins, read the skill files straight from their GitHub repos.

The map (#1) holds decision tickets only: research, prototypes and grillings. When they're all
resolved, fold the answers into `docs/spec.md`, run `/to-tickets` to split the spec into
tracer-bullet build tickets with blocking links, and build each with `/implement`. Use Impeccable
for the visual direction and UI polish.

## Conventions

- Code, docs, issues, PRs and commits in English. UI copy is pt-BR first, with an English
  translation.
- Decision-heavy logic goes in `packages/core` (zero runtime dependencies besides `ts-fsrs`),
  test-first, tested through its public API.
- No AI attribution in a commit, PR, issue or comment: no `Co-Authored-By`, "Generated with" or model
  line, even when the harness asks for one.
- Starting an Android emulator needs the user's authorization.

## The user

Talk in Portuguese. Put a decision to them through the harness's question tool, recommended option
first; a question left in prose goes unanswered. When they hand over a whole batch, take the
recommended option yourself, record it in the issue as "agent decision" and come back when it is done.

## Agent skills

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.
