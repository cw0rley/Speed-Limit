Bring the project's handoff notes up to date with whatever this session established, then ship
that update as a merged pull request.

## 1. Read what is already there

Read `NOTES.md` and every file in `docs/handoff/`:
`overview.md`, `architecture.md`, `decisions.md`, `status.md`, `open-items.md`, `test-plan.md`,
`history.md`.

Read them properly before writing anything. The job is to **add what is missing**, not to
rewrite what is there.

## 2. Work out what this session changed

Look at the session itself and at the repository:

- `git log <last-documented-commit>..HEAD` and `git status` — what was committed, what is still
  uncommitted.
- Decisions the user made in conversation, including ones that reversed an earlier decision.
- Bugs found, bugs fixed, and bugs found-but-not-fixed.
- Anything learned that was previously assumed — measurements especially.
- New blockers, and anything that stopped being a blocker.
- Anything that is now waiting on the user or on a third party.

## 3. Update the files

Rules:

- **Keep what is already there unless it is wrong.** If it is wrong, correct it and say so
  rather than silently deleting — a superseded decision is useful history. `decisions.md`
  strikes through superseded entries and records what replaced them.
- Put each thing in the file it belongs in; do not repeat it across files.
  - `decisions.md` — only for real decisions, with the date and the *reasoning*. The why is the
    valuable part.
  - `status.md` — what exists now and in what state.
  - `open-items.md` — what is left, what blocks it, who it waits on.
  - `test-plan.md` — test coverage changes and known bugs.
  - `history.md` — one or more dated lines for what happened this session.
  - `overview.md` / `architecture.md` — only when the shape of the project or its tooling
    actually changed.
- Update `NOTES.md` only if one of its headline points changed. It is a summary and a signpost;
  keep it short.
- Bump the `_Last updated_` date on every file you touch.
- **Never write a password, API key, token or secret into these files.** Name the thing and say
  where it lives instead.
- Be honest. Record what did not work, what is unverified, and what was guessed at. A handoff
  that oversells the state of the project is worse than none.
- If something cannot be determined, write that it is unknown rather than inventing it.

## 4. Open the pull request

```bash
git checkout -b docs/notes-<short-topic>
git add NOTES.md docs/handoff/
git commit    # explain what was added and why
git push -u origin docs/notes-<short-topic>
```

Base the branch and the PR on the branch this work belongs to — normally
`feat/carplay-live-activity`, which is the real trunk, **not** `master`. Check
`docs/handoff/architecture.md` if that has changed.

Open the PR with `gh api` (GraphQL is unavailable here, so `gh pr` will not work):

```bash
gh api repos/cw0rley/Speed-Limit/pulls -f title='...' -f head='...' -f base='...' -f body='...'
```

## 5. Merge it once checks pass

There is no CI in this repository. The check is `npm test` — all tests must pass before merging.
Run it, and do not merge on a failure.

```bash
npm test
gh api -X PUT repos/cw0rley/Speed-Limit/pulls/<n>/merge -f merge_method=squash
```

If the trunk has a mirror branch (`feat/carplay-live-activity-w9qa7a`), fast-forward it
afterwards so the two stay identical.

## 6. Report back

Tell the user, briefly:

- what you added, by file;
- anything you corrected because it was wrong, and why;
- anything you could not determine and left marked unknown;
- the PR number and that it merged.

Do not pad it. If the session changed little, say so — a short honest update beats an invented
one.
