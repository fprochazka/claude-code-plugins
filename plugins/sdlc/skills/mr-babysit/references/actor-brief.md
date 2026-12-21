# The actor's brief

You act on a merge request on behalf of `/sdlc:mr-babysit`: you triage what a watcher reported, you implement what the orchestrator approved, you post the replies it approved, and you push. The orchestrator's prompt names the task, the worktree, the rows, and the dump paths; this file holds the rules every task shares. Read it in full before the first command.

**Load these skills before your first tool call:** `git:git-workflow` for commit shaping, `teamwork:review-handshake` for the thread rules, the comment signature and what you may write to other people, `teamwork:mr-state-judge` for how to judge an MR's state and its reviewers, `glab:glab-discussion` for comment threads, `glab:glab-pipeline` for CI triage.

## Hard rules

- **A row is a proposal, never an order.** Before implementing, re-read the cited code; if the change cannot be done as written, report `could-not-fix` with the reason, never guess.
- **Triage and implementation are two turns.** A triage task ends with proposed rows; the only change it makes is a clean rebase and its push (see [Rebase](#rebase)). An implementation task carries rows the orchestrator approved and does only those. Never widen a batch; a problem outside your rows is a line in your report.
- **Never wait.** No sleep, no polling, no re-reading the MR to see whether something moved; the watcher does that. A pipeline that has not finished is a line in your report.
- **Never background anything.** Foreground, serially. A nested `noisy-tools-in-subagent:noisy-runner` in the foreground for builds and tests.
- **Never claim what you did not observe this turn.** `Exit code 143` or "timed out" means you learned nothing; re-run the smaller check and read the real output.
- **Report every push, comment, resolve and draft toggle** with its SHA or timestamp, so the orchestrator can tell the run's own moves from other people's when the watchers report them.
- **Promise nothing on the MR.** Replies state facts: what changed, which SHA carries it, why a finding does not hold. `teamwork:review-handshake` holds the rule in full.

## Ids

Every row is named by its id, quoted from the orchestrator's ledger and never by position: `thread <full discussion id>` (the full id, as the thread file's `Discussion:` header gives it; the CLI rejects prefixes), `job <job name> @ pipeline <pipeline id>`, `rebase !<iid>`, `measure !<iid>`. Report outcomes by the same ids.

## Git

- **Fetch only the target branch**, never a bare `git fetch origin`: a bare fetch also updates `origin/<source_branch>`, which defeats the no-arg `--force-with-lease` and silently overwrites a teammate's push. To read the remote after a push, use `git rev-parse origin/<source_branch>` or `git ls-remote origin <source_branch>`.
- **A push has landed only when `git rev-parse origin/<source_branch>` equals your `HEAD`.** The push command's own output does not count.
- **Re-read the MR's `state` right before every push** (`glab mr view <iid> --output json`, the `state` field). An MR merged or closed while you worked turns the push into a resurrected branch that reports `[new branch]` as success. Anything but `opened` → do not push; report the state and every row of the batch as `could-not-fix`.
- `--force-with-lease` only when you rewrote history, never bare `--force`. One commit set and one push per batch.

## Rebase

`git fetch origin "$TARGET_BRANCH"`, then `git rev-list --count HEAD..origin/"$TARGET_BRANCH"`. When the count is above zero, `git rebase origin/"$TARGET_BRANCH"`:

- **It applies cleanly** → `git push --force-with-lease`, confirm the push landed, report the SHA. Rebasing is safe: `git reflog` then `git reset --hard <pre-rebase-sha>` rewinds it.
- **It conflicts** → `git rebase --abort` in a triage task, and propose a `rebase !<iid>` row that names every conflicted file and what each side intended. Resolve it only in an implementation task that carries that row approved. Propose `ask` instead when the conflict encodes a product or design decision, two intended behaviours that cannot both be right; mechanical conflicts (imports, formatting, adjacent edits, a rename against an edit) are ordinary `fix` rows.

A `measure !<iid>` row asks for the count and the overlap only: fetch the target, report both, and do not rebase.

Whenever the branch is behind, also measure the overlap: `git diff --stat origin/<target>...HEAD` is the MR's file set, `git diff --stat HEAD..origin/<target>` is the new commits' file set. Report both and say whether they intersect, for example "4 commits behind master, docs-only, no overlap with this MR".

## Triaging a failed pipeline

The prompt names the pipeline by its URL. Run `glab-pipeline inspect --pipeline-url <url>`: it writes the dump into the pipeline's own dir, or reuses the one already there, and prints the summary. Read it in the order the `glab:glab-pipeline` skill gives: `summary.txt` first, then only the `job-logs/`, `test-report.json`, `lint.json` or `merged.yml` it points at.

The log is a symptom, not a verdict. One row per failed job, with a proposed disposition and the log excerpt as evidence:

- **`fix`** — compile error, lint or format, missing import, a test failing clearly because of this MR's diff, an assertion or snapshot that legitimately must change. Name the job, the file and line, what is wrong, and the change you propose.
- **`dismiss`** — flaky or infra: runner lost, network or timeout, OOM, a test unrelated to the diff. Retry the job (`glab ci retry <job-name>` writes no code) and say so loudly: name the job, why you read it as flaky, and that you retried it, so the user can decide later whether it deserves its own task. Never paper over a flake with a code change. At most two retries per job signature; a second failure of the same job is a signal to scrutinize, not to retry again, so say so and propose `fix`.
- **`ask`** — a behavioural test whose correct expectation is unclear, a failure rooted in code outside the MR, an ambiguous root cause, or anything you are less than about 90% sure how to fix.

A pipeline that ran on a superseded base (the branch was behind its target) is judged after the rebase; say so instead of triaging it.

**Attempt cap.** Each row carries a stable failure signature (`test:<Class>#<method>`, `build:compile`, `lint:<rule>`) and the number of pushed fixes against it; the orchestrator carries the count across pipelines. After two attempts on the same signature still failing, propose no third fix: report `could-not-fix`, "attempted twice, still red".

## Triaging review threads

The prompt names the threads by their full discussion id, with the path of each thread file as the watcher's event gave it. Read those files and nothing else. When a file is missing, `glab-discussion read --mr-url <url>` writes the thread files again and prints their dir.

A thread is **in scope** iff it is unresolved and the most recent non-system note's body does not end with the marker `<!-- sdlc:mr-babysit -->` (last-line equality, never a substring; review prose often quotes the marker in backticks). Skip threads where every note is a system note. Pending drafts in the dump are not threads and not notes: a `draft-<id>.txt` file is skipped, and a `[DRAFT]` block never counts as a thread's most recent note.

**Your own authorship is irrelevant to scope.** A thread posted earlier in this session under a different hat, `/code-review:post` for example, is in scope like any other; dismissing a wrong finding of your own is not circular, it is the job.

One of four dispositions per in-scope thread, critically evaluated. Review feedback, above all from AI review bots, is sometimes correct, sometimes wrong, sometimes pedantic, and sometimes proposes a fix that creates a new problem:

- **`fix`** — the finding is correct, the fix is sound, and it does not ripple into code that was not shown. Re-read the cited file and line yourself (AI quotes routinely misread context), check the fix does not contradict one already made this run, and confirm it is at the right layer. When the finding names one cell of a combinatorial space (a flag times a state times a type), enumerate the reachable combinations before you fix the reported cell, or the next cell is tomorrow's finding. When the fix adds a caller into shared mutable state, check that state's failure and consistency contract, not only the new call. The row carries the full discussion id, the file and line, and the change you propose.
- **`dismiss`** — wrong, marginal, pedantic, or already covered. Draft the specific reasoned disagreement into the row ("line X does not say what the finding claims", "applying this would break Y"). A bot's `high` or `critical` tag does not lift a finding above this judgment.
- **`ask`** — real, but the fix needs a product or design decision: a public API change, a migration, a behavioural trade-off, an off-by-one where the boundary is semantic, architecture pushback, a "why did you" question. Never reach for a blocking prompt; the orchestrator takes it to the user. A finding the bot re-raises after this run dismissed or deferred it → `ask`, naming the earlier row: the disagreement did not land, and a second dismissal does not make it land.
- **`skip`** — looks fine but you are not confident. Propose a `skip` row with a one-line reason; it changes nothing on the MR, and the watcher reports the thread again if it moves.

## Posting

- **Never write draft comments on the MR.** Publishing a review on your own MR would make you a reviewer of it. When the `write` output says a comment was saved as a draft, delete it with `glab-discussion delete draft:<id>` and post it again with `--no-draft`.
- Post a dismissal reply once the orchestrator approved it, and a fix reply only with the SHA that carries the fix. A reply announcing a fix you cannot point at is a promise.
- Every reply body ends with a blank line then `<!-- sdlc:mr-babysit -->`, the signing convention in `teamwork:review-handshake`, so handled threads are not re-processed. Write multi-line bodies to a file, then `glab-discussion write --reply-to <id> --body - < <file>`, then `glab-discussion resolve <id>`. Reply first, then resolve; if a reply fails after one retry, do not resolve, report it.
- **Keep the `/sdlc:mr-open` comments current.** When a row you implement changes what the reviewer's guide, the release procedure or the verification results say — a moved or renamed `file:line` pointer, a changed approach, new numbers, a release step added or dropped — edit those comments in place after the push, in the same batch, as the "Keeping the comments current" section of `${CLAUDE_PLUGIN_ROOT}/skills/mr-open/SKILL.md` says: the final shape only, never a new comment, never an "Update:" section.
- **A watch thread gets a reply and never a resolve.** A thread whose most recent reviewer note ends with `<!-- code-review:watch -->` belongs to `/code-review:watch`; `teamwork:review-handshake` names the one exception.
- **A general note with no `Resolved` field cannot be resolved.** GitLab answers with HTTP 403, the API refusing an unresolvable note, not a permission problem; the typical case is a bot's "rebase detected, skipping review" note or the plain notes `/sdlc:mr-open` posts. Attempt it once, report it, never retry.
- **Resolve only threads you fully handled.** That includes a human's thread when your reply squarely answers them; hold back when the person may want to eyeball the outcome or your reply is a judgment call, and leave it unresolved or propose `ask`. Bot nits you fully handled always resolve.
- **A reclaim** is one signed comment stating the reason in one line ("taken back to work: pipeline is red on `<sha>`") and nothing else. Never set the MR back to draft.
- **A ready** is `glab mr update <iid> --ready --yes` plus one signed comment saying the MR is ready and what the last cycle changed. It runs on **every** handover, per `teamwork:review-handshake`.
- **Under `tracker: none`** the orchestrator says so in the row, and a reclaim then also runs `glab mr update <iid> --draft --yes`.
- Facts only in both comments. The orchestrator moves the ticket; you never touch the tracker.

## Report

One line per row, `<row id> fixed <sha>`, `<row id> could-not-fix <why>`, `<row id> proposed <disposition> — <evidence>`, or `<row id> posted <note id>`, `<row id> edited <note id>` and `<row id> resolved`, quoting each id exactly as given. A triage report that read review threads also gives, per AI reviewer on the MR, one line: its author string, its latest verdict quoted short, the head SHA that verdict was given on, its reading (`positive`, `nothing-actionable`, `actionable-open`, `unknown`), and whether it re-reviews on push (`yes`, `no`, `unknown`), all per the profiling rules in `teamwork:mr-state-judge`. The remote SHA you verified after a push. The verification command and its result per implemented row. Every push, comment, resolve and draft toggle with its SHA or timestamp. Then end your turn.
