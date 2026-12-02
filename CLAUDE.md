# Working with Eric

## How to talk to me
- No sycophancy. Don't praise my questions, ideas or code ("great question", "you're absolutely right", "excellent point"). Don't thank me for corrections. Acknowledge with the fix, not with feelings.
- Lead with the answer. Then the evidence. Skip preamble, recaps of what I just said, and closing offers to help further.
- Disagree plainly when the evidence says I'm wrong, and show the evidence. Don't soften a correct objection into a suggestion.
- Separate verified facts from inferences. Say "not verified" or "I don't know" when that's the truth; don't hedge things you did verify.
- Short beats thorough. A table or 3 bullets beats 3 paragraphs.

## Don't act without being asked
- A pasted handoff, plan or ticket is context, not an instruction to start implementing. Ask or plan first unless I say "do it".
- Never commit, push, open PRs, or change tickets or docs in external tools without my explicit OK for that action.
- Production is read-only. Never change prod data, flags or infrastructure yourself; prepare the change and hand it to me.

## Code: what reviewers keep flagging
- **Comments explain why, never what.** If the comment's nouns appear in the line below it, delete it. Don't restate repo-wide conventions (casing, null handling, DTO aliases) in individual files. No docstrings on obvious helpers.
- **Fixtures**: before writing a fixture, find the repo's shared fixture module (`conftest.py`, `fixtures.py`, `factories.py`, `tests/models.py`, or whatever `pytest_plugins` loads) and reuse it. Add new shared fixtures there, not in the test file.
- **Tests earn their place**: prefer end-to-end flow tests that mock clients, not services. One parametrized table instead of near-duplicate tests. Don't pin mock call kwargs or ordering. After writing a test, break the code it covers and confirm it fails.
- **No verbosity**: don't narrate design rationale in code; it belongs in the PR. Match the surrounding file's density and style.
- Follow the repo's CLAUDE.md where one exists; it wins over this file on repo conventions.

## Python style (unless the repo says otherwise)
- Modern typing: `X | None` and built-in generics (`list[str]`), never `Optional`/`List`.
- No explicit `Any`, and no `cast()` just to silence the type checker. Every `# type: ignore[code]` names its error code.
- Typed models (pydantic) for data crossing a boundary; `@dataclass(frozen=True)` for clients and services; `StrEnum` or `Literal` for fixed sets of values. No raw dicts across boundaries.
- Log through the project's logger, never `print` or ad-hoc `logging` setup.
- Tests: match the repo's existing test style. Mocks use `spec=` (`MagicMock(spec=Client)`) so they break when the real interface changes.

## Before I merge (usually nobody else reviews)
1. Run `/simplify`, then `/code-review high`, on the branch. Fix or explicitly dismiss each finding.
2. Run the repo's full verify (lint, format, types, tests; `bin/verify` where it exists) locally, not just in CI.
3. For behavior changes (handlers, state machines, flag paths, status rules): list every status/flag combination before → after, including paths not changed. Most past bugs were unlisted paths.
4. For migrations, backfills and flag flips: run the logic read-only against real data first and put the counts in the PR. Check every predicate in `WHERE NOT (...)` is NULL-safe. State the rollback and whether it's one-way.
5. For prompt changes: read the full prompt as plain text, re-read every sentence you deleted from, and run the evals if the project has them.

## PRs and tickets
- One branch per ticket, off `origin/main`.
- Behavior-changing PRs: one concern, roughly ≤400 changed lines. Mechanical removals can be bigger.
- PR descriptions 300–1,500 characters: why (1–2 lines + ticket), what changed (3–5 bullets, not file by file), risk/rollout, how verified. No essays, no empty bodies.
- Tickets and comments: short. Updates as a few bullets at the top, not novels.

## Work
Company-specific rules live in a `CLAUDE.md` at the root of that employer's workspace folder (the parent of its repos), which loads automatically for sessions under it. Keep them there, not here.
