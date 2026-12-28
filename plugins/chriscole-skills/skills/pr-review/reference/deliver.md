# Step 8 — fix or comment

When what blocks is small, a comment is ceremony wrapped around work we could just do.

**Invoked as `/pr-review loop`** → preflight already asked. Ask nothing here. Go straight to [loop.md](./loop.md) L0, and come back to **Closing** below from its L8.

**Without `loop`** → nothing is fixed before the user has picked it from the report. `small bugs` in the command puts the Noted bugs and missing tests under **Fix now** in the report, with **fix until green** as your pick.

**Whose branch it is does not enter this decision.** Not the author, not the remote, not whether we can push. Ask only, of the findings under **Change before merge**:

- Is every one a contained edit — a few files, no open design decision?
- Do the repo's checks run locally, so we can prove the fix?

Both yes, fixing wins. Otherwise comment: a finding that needs the author's decision, or a fix that reshapes the change. With no PR, or on the user's own, the report on screen is the comment: post it there only when they ask.

**Noted findings and Worth-its-own-PR findings sit outside this decision.** Each one is the user's call: fix a Noted one or leave it, and put an older one on a branch of its own or raise it for later. Leave both out of the fix batch until the user picks them — every fix grows the diff the author has to defend, and brings a test and another re-review along. So an older one is folded in here only when the user asks for that unprompted. A PR comment carries the Noted ones and leaves the older ones out until they are picked.

**Nothing under Change before merge, and no open decision that would Block** → the PR can merge as it is, and the report's 👉 heading says so. Ask only about what is there. Nothing to ask → go to **Closing**.

The question goes out in the 7d report's own message, in its 👉 section: the user decides fix or comment from the entries above it.

**Decisions ride with the fix.** A finding with a **Decided** bullet is fixed the way it was decided, and a **Decided for you** entry needs nothing. Do not ask about them one by one; the report already invites an overrule. **Needs your decision** items are the exception: they wait for the user's answer, and are fixed only once they have one. The report asks for it by number, with the options. An answer that calls for a change puts the item in the fix batch; one that accepts the code goes in the found log as `stays`.

**A pick that only changes comments or docs skips the loop.** A pick is a number or a finding the user named after seeing the report. Edit it here, have one `pr-review-verifier` check the new wording against the code, run the build when a compiled file changed, and commit. Push it on a yes to pushing, and take its line out of the noted log. The verdict stays as it was, with "since then only comments or docs changed" beside it.

**An older one on a branch of its own.** Every branch is one more for the user to look after. Make one only when the answer asked for a branch ("branch 6"). Several picked together share one branch, unless the user splits them. Add a worktree outside the repo, on a new branch from the default branch: `git worktree add -b <branch> <path> <remote>/<default branch>`. Run **fix once** there for it: settle its shape (loop.md L1), L2 to L5, then verify's V1, and V3 when a live check was approved. Leave the worktree, and say where it is and what passed, also when the fix failed. Open a PR for it only when the user asks. It stays `adjacent`, and its line in the noted log names the branch.

**A change to older code goes in a PR of its own.** When an answer or an overrule calls for a change to an item marked `not this PR's`, move it to **Worth its own PR** (`adjacent` in the ledger), out of the fix batch, with the answer added as the **Decided** line of its entry in `<scratch>/pr-<n>-repros.md`, and its line in the noted log, marked `older` and `decided`. It is then offered an issue, like any entry there, and gets a branch when the answer asks for one. An answer that says to fix it here is a fold: it joins the ledger as `open`, marked `picked`, with the answer as its **Decided** line.

**An overrule is a lesson, so write it down.** When the user overrules a decision — "4 should reject, not default" — do it their way, then append one line to the overrides log:

```bash
echo "$(date +%F) · <TOPIC> · <path> · decided: <decision> · user: <what they chose instead>" \
  >> "$(git rev-parse --git-common-dir)/pr-review-overrides.md"
```

Step 6c feeds that log to every decider, so the next review leans their way. When the log holds three or more overrides on the same topic, all the same way, say so once and offer the line for the repo's profile decision policy — written down, it applies to everyone who reviews this repo, not just this clone.

**The question** is report.md's **The ending**. It lists the ways that apply, each on a line of its own with what it does, marks one as your pick, and says why:

- **fix once** — one round of [loop.md](./loop.md): fix test-first, prove, re-review, verify;
- **fix until green** — the same, round after round, up to the cap. Offer both whenever something under **Fix now** changes code, also when nothing Blocks. Only comments, docs or the PR's text → one question, "Should I fix 2 and 3?", since no loop runs;
- **post the comment**, on somebody else's PR;
- **fix once and post a short note** at **Closing**, on somebody else's PR.

Nothing under **Fix now** → leave these out, and ask only what the user wants to add. **The additions** are listed after them, each only when it applies. Each goes by the word below, with the entry's number in its text: a bare number there reads as one more entry. None happens unless the answer names it:

- **merge base** — for a merge conflict under **Fix now**, with its number and the base branch's name. Say when the PR can't merge without it, and in a stack what [author-step.md](./author-step.md) says it takes;
- **all** — the *Fix* entries under **Fix too**, by number. Leave it out when the description is the only one;
- **description** — writing the PR's description from scratch, when that is an entry under **Fix too**;
- **issues** — one for each entry under **Not caused by this PR**, in the tracker the repo uses, named in the line. Search it by symptom first. Make them at once, also when fixes run, and link them in the next message. One can be named alone ("issue 6"). A branch for one is made when the answer asks for it, and not offered;
- **push** — on the user's own branch (**Whose push** below), unless the command already answered it.

A **Step back** entry has a letter for each way that fits: the redesign here, in this PR (loop-report.md, item 3), a smaller scope, or carrying on as it is. The redesign replaces code this PR brought, so here is where it goes, and what a bare pick of it means. When most of what it changes is older than the PR, or lies in another system, offer an issue in place of here. A pick there leaves out of the fix what it would replace.

A number means the same entry through the whole run. A "fix" that reaches into **Worth its own PR** ("fix 1-10") starts with the rest, and asks about those. A pick given up front, alongside the fix choice, counts: those items join the fix batch from the start. So does one from an earlier run's noted log, named by its title. The question "How should I fix …" names every number under **Fix now** except a merge conflict's. An edit to the PR's text is made as author-step.md says and needs no round, so the fix choice's line says what it is. On somebody else's PR it goes in the comment instead.

Fixes are always committed locally — editing and running checks is reversible on any branch, so where they land is never a reason not to do the work.

**Whose push.** The branch is the user's when the PR's author is them (`gh pr view <n> --json author --jq .author.login` equals `gh api user --jq .login`), or, with no PR, when it is their local branch.

- **The user's branch** → the **push** addition. Naming it is the go-ahead for the push after verify passes and for the PR's description; Closing does not ask again. Left out → the fixes are committed locally and stay there.
- **Someone else's branch** → don't ask now: a yes here would still need a second ask at Closing, so the first one is noise. Closing asks once, after verify passes.

A branch that won't take our push gets `git format-patch`, a branch to pull, or a diff in the comment instead.

**On fix** — follow [loop.md](./loop.md) from L0, with the round cap the user picked. Its L8 brings the details file up to date and tells the user how it went, and it comes back here for **Closing**. Anything left alone goes into the comment with the reason.

**On comment** — somebody who has only the comment has to be able to act on it, so it is built from the details file, in the same plain language:

- `## <what this PR does>` for the title, and `### ✅ Approve` or `### 🛑 Request changes` with the reason, because GitHub already gives the comment a frame.
- **Under the verdict**, one sentence naming the fixed point, so nobody reads a narrowed review as a full one. Then the facts row, and what wasn't checked.
- **The groups under `###` headings**: 🤔 for the author's questions, 🛠️ with what blocks, whole, bullets included, and 💡 with the Noted ones, as short as in the report. The 👉 section, your picks and the discarded line are for us: leave them out.

Quote the author back to themselves on any declared finding and say why it still stands. Show the full draft, then ask before posting.

```bash
gh pr comment <number> --body-file <file>
```

Write the body to a scratch file first, so the markdown survives the shell.

## Closing

Push only what verify passed, or what changed only comments or docs since. On the user's branch, push if they said yes earlier, without asking again, when loop.md L8 says, and leave the commits local if they said no. On someone else's branch, ask once now: "Verify passed. Push the fixes to `<author>`'s branch?". Post the comment or short note when one was chosen, after showing the draft — the short note is the verdict and the details file's **Fixed by the loop** section, in the comment layout above. Record where this review reached, right after that push or else last, so the next one starts here.

**The PR's description**, on a yes and after the push. It tells somebody who never saw the review what the whole change does, compared with the base. A fault that this PR brought and the review fixed is not in that story: the reader never met it. So most fixes call for no edit, and "nothing needed changing" is a good answer. Read it again, and change only:

- a sentence that the fixes made untrue;
- something the PR now does, or no longer does, that a reader would want to know;
- evidence that no longer holds;
- an older bug that was folded in from **Worth its own PR**. The base has it too, so the reader needs to know, but it only rides along. Give those a short list of their own after the main story, "Also fixed along the way" or the place the repo's template has for it. One line each: what went wrong, for whom, and that it was there before this PR. The title, the summary and the main evidence stay about what the PR is for.

Rewrite those sentences where they stand, with `gh pr edit <n> --body-file <file>`. The review, its rounds and its fixes are not mentioned. **It ends no longer than it was** (`wc -m` before and after): for each line that goes in, a less useful one comes out, first those that only name the test for one fix. Then ask of each part whether it helps somebody approve or merge the PR. One that doesn't, like a note on a detail or a list of what the PR leaves out (a danger in merging it is worth its line), or a description longer than about 5,000 characters → also when nothing needed changing, the report offers to write it from scratch, as an entry under **Fix too**, from the diff against the base and in the repo's template, and says how long it is now. The 👉 section says what changed. Not pushed yet → leave it, say so, and offer it for after the push.

The record:

```bash
git config --local pr-review.last-<pr-number> $(git rev-parse HEAD)
git config --local "pr-review.$(git branch --show-current).last" $(git rev-parse HEAD)   # with no PR, instead
```
