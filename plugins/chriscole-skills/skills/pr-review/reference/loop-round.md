# One round of the fix loop: L2 to L5

[loop.md](./loop.md) sends you here with `open` findings in the ledger, and says when a round follows. Two things come
up in more than one step:

- **The author's lines.** A fix may not quietly undo a decision the PR made. The fixer's `REVERSES` (L2) names such a
  line, `authors-lines.sh` prints one (L3), or a skeptic or finder in L3 or L4 names a decision that the fix undoes
  → read [loop-authors-lines.md](./loop-authors-lines.md) then: it says whether the line is **covered** or the fix is **held**.
- **A fix comes out of the tree**, whichever step says so, or **own hunks only** is named → read
  [loop-take-out.md](./loop-take-out.md) before you touch the files.

### L2. Fix

**Group the open findings by the files their fixes touch**: where the fault is, and every file the **Fix** or
**Decided** line needs changed. Findings that share a file or test file, or a file and its direct caller, are
one group. Two fixers never hold the same file: nothing stops one overwriting the other. A finding whose
**Decided** line says to add a test harness also owns the manifest, lockfile, solution and config files the
harness needs: name them in its file set.

Spawn one `pr-review-fixer` per group, **all in a single message**, to work in this tree.

**When two groups' checks build into the same output**, the second would compile the first's half-written edit,
so it waits for the first. When waiting costs more than one more install and cold build, give it a tree of its
own instead: `fixer-tree.sh add` on a path outside the repo before any fixer starts, that path as its
`<repo path>`, and `fixer-tree.sh back` once every fixer has returned. When `back` fails, the groups
overlapped: run that group's fixer again in this tree.

> Fix these confirmed defects in `<repo path>`, test first: for each one that breaks a claim, write a test from its Repro, run it and see it fail for the finding's reason, then make the smallest change that turns it green. Your files: `<paths>`, plus their test files. Touch nothing else.
>
> **Finding <id>:** <title>
> `path:line`
> - **What happens** — <copied from the report>
> - **Why** — <copied>
> - **Repro** — <copied>
> - **Fix** — <copied>
> - **Decided** — <copied, when the finding has one>
> - **Cases** — <the decider's `CASES` line, when it has one>
>
> <next finding in the group…>
>
> **Checks for these files:**
> ```
> <the build and test commands step 2 found, narrowed to these files' project or module>
> ```
>
> **Existing tests for these files:** `<test paths, or "none — nearest tests for this project: <path>">`
>
> **Standards digest for these files:**
> ```
> <the digest entries for these paths>
> ```
>
> **Stated intent — verbatim, so the fix does not undo a decision the author made:**
> ```
> <the Stated intent block, whole>
> ```
>
> **Decisions in the code — comments this PR added in these files that state a choice. Fix inside them; reversing one is `needs-decision`:**
> ```
> <the 4b entries for these paths, or "none">
> ```
>
> **Counterpart — the other system's source, read-only:** `<path>`, version `<branch or tag>`; look in <where to look>. Omit when the review had none.
>
> **Who wrote what:** the PR starts after `<PR base>`; the loop's own commits start after `<start>`. A line from a commit in `<PR base>..<start>` is the author's; one from after `<start>` is the loop's.
>
> Return the schema from your instructions and nothing else.

Copy the finding's bullets, do not re-summarise them; a `picked` Noted one has its Repro and Fix in
the waiting file or the noted log. On a second attempt, add why the first one failed under the finding, as **Last attempt
failed because:** — the skeptic's `REPRO` against the fixed code, the red check that passed, or the
failing check line. When its files also hold the uncommitted fix of a `fixed` finding, add **Keep:** with that finding's
title, diff and test: those lines stay, and that test still passes when the fixer is done.

**Apply the returns:**

- `needs-decision` → L2b, with the fixer's `OPTIONS`.
- `failed` → one attempt; back to L2 next round.
- `fixed`, with `RED` and `GREEN` filled in → L3.
- `fixed`, with `RED: none — no claim` → check the change. It leaves behaviour as it was (copy, layout,
  styling, a label, docs, a rule breach cured, or a redesign) → L3, where the skeptic is the whole proof. It
  changes what the code does → `failed`: "the change has a claim, and no test".
- `fixed`, with any other `RED: none` → L3 without the red check, and `no test` in the ledger and the
  report.
- `fixed`, with a test but no `RED` line → `failed`: "the test was never seen to fail".

Then three more fields of a `fixed` one:

- **`REVERSES`** lists a line that is not covered → held.
- **`COUNTERPART: not checked`** on a fix that crosses a boundary → `failed`, "the other system's handling
  was not read", when the review had a counterpart. When it had none, carry `counterpart unchecked` into
  the ledger and the report.
- **`CASES`** lists one that worked at `<start>` and now fails → `failed`, with the case as the reason, unless the
  **Decided** line's cost names it. No cases were run on a rule that has them → `failed` too.

**Take every `failed` fix out before L3**, whichever rule failed it.

### L2b. Decide

Only when something waits on a choice: a fixer returned `needs-decision`, a fix is **held**, an L3 skeptic
left a fix unsettled, or there is a chain (L4). The first two, when they come from this round's fixers, run
now, with every fixer back and the tree quiet. What L3 raises runs in the next round's L2b, or, when no round
follows, before L5 commits. A reworded comment is asked about at once ([loop-authors-lines.md](./loop-authors-lines.md)). What L4 raises runs right after L4, before L5 commits, in every round. So does a chain that [loop-chain.md](./loop-chain.md) sends to a decider.

Spawn one `pr-review-decider` per question, **all in a single message**, with
[decide.md](./decide.md)'s prompt: the question is the fixer's `NOTE`, the competing shapes are its
`OPTIONS`, and the intent brief, digest and overrides log are the review's. Apply what comes back:

- **decided, `CHANGE: needed`** → `open`, with the decision and its `COST` as its **Decided** line, for the next round.
  Asking **does not count as an attempt**.
- **decided, `CHANGE: none`** → `ruled-fine`, when it passes decide.md's check of what it costs.
- **settled confirmed** → `open`, with the decider's `REPRO`. **Settled refuted** → `dropped`, with the
  evidence in the discarded file.
- **escalate** → `escalated`, once it clears the bar as decide.md says. The loop goes on without it.

A held fix goes by [loop-authors-lines.md](./loop-authors-lines.md) instead, and a chain that is taken out or replaced
by [loop-chain.md](./loop-chain.md). A fix L3 left
unsettled goes by what the answer keeps: settled refuted, or a `DECISION` that keeps the fix → `fixed`, with
any decision as its **Decided** line. Any other answer takes its state from the list, and the fix comes out,
**own hunks only**; **settled confirmed** counts as an attempt.

A finding a fixer sends back to L2b a second time, after it already had a decision, is `stuck`. When no
round follows, a decision that needs one to apply (`CHANGE: needed`, or a fix held out of the tree that
stands) leaves the finding `open`, with its **Decided** line, for the report.

### L3. Prove

**Red check first**, to see that each test catches its defect:

```bash
bash <skill dir>/scripts/hold.sh out <scratch>/<id>.fix.patch <the finding's non-test FILES>
<the fixer's RUN command> 2>&1 | tail -30   # must FAIL, for the finding's reason
bash <skill dir>/scripts/hold.sh in <scratch>/<id>.fix.patch
<the fixer's RUN command> 2>&1 | tail -30   # must PASS
```

One finding at a time. When its non-test files hold another finding's hunks, take the whole group's
non-test files out together, and expect every one of the group's tests to fail. `hold.sh in` failing is
failure-modes' "patch does not re-apply": stop.

- **Fails without the fix for the finding's reason, passes with it** → proved. On to the next check.
- **Passes without the fix, or fails for another reason** (a missing import, a broken setup) → the test
  proves nothing. Take the fix out, one attempt, back to `open`, with that as the reason.
- **Can't compile without the fix**, since it names something the fix added, or passes because another uncommitted
  fix went out with it → take out by hand only the line that stops the Repro, see the test fail for the finding's
  reason, and put the line back. `tree-id.sh` has to print the same id before and after.

**A finding that is itself a missing or weak test** has only tests in `FILES`. Skip `hold.sh` for it: given
no files, it acts on the whole tree. Make the fixer's `BREAK` edit, run the test, and undo the edit: it must
fail with the edit in place, and pass without it. Several edits go one at a time.

**Then the author's lines**, whatever the fixer's `REVERSES` said. For each fixed finding, `authors-lines.sh
<PR base> <start> -- <the finding's FILES and TEST>`: compared with `<start>`, it also sees a line that an earlier
round rewrote or put back. A line it prints is held unless covered.

**Then the machine**: the repo's build and full test suite, filtered, as step 2 does. It catches a fix in
one group breaking another. Start it when every red check has ended, a script in the background included, and
`tree-id.sh` prints the id it printed before the first one: a build that overlaps a red check compiles the
broken code. When it is green, record in the ledger `machine green at tree
$(bash <skill dir>/scripts/tree-id.sh)`, its filtered totals, and for each fixed finding's `TEST` the line
from that run showing it passed (grep its name from the runner's verbose or list output). Verify reuses
this when nothing has changed since.

A failure is a finding of its own. It needs no skeptic, its failing line is its `Repro`, and the failing
test is already its red. Never commit a red tree: the failure joins the next round's fixes, so go straight
back to L2 with it.

**When no round follows** → read [loop-take-out.md](./loop-take-out.md), **The machine is red**: it finds the group that
turns it red and takes that out. A red machine makes no repair round due, since nothing is committed yet.

**Then one skeptic per fix**, a `pr-review-verifier` with the claim as it was, all in a single message, and L4's
finders in that message too. Findings that one rule or one change settles are one fix: their skeptic gets the lines from
**Claim** to **Rule**, and **The regression test**, once for each, under its id. All of them only read: change nothing in
the tree until the last one is back.

> Try to refute this claim about `<repo path>`, as the code stands in the working tree now.
>
> **Claim:** <the original defect sentence>
> **Consequence claimed:** <what breaks and when>
> **Where:** `<path>:<line>`
> **The repro that confirmed it before:** <the original REPRO>
> **Rule:** <as in step 6's prompt, and omitted when that omits it>
>
> The code was changed to address this. The change:
> ```diff
> <git diff -- <the fixer's FILES>, for this finding's hunks, test included>
> ```
>
> **The regression test:** `<TEST>`, run with `<RUN>`. It failed without the change and passes with it. Judge whether it actually exercises the claim — a test that asserts something next to the fault proves nothing. *Or, for a fix with no claim:* none, since it changes only <what the fixer's `RED` names>. Judge the change itself. *Or, for a finding that is a missing or weak test:* `<TEST>` is the fix. It fails with `<BREAK>` in place and passes without it.
>
> **Lines this PR wrote that the change removes or rewrites:** <the author's-lines check above, each with what it said and, when covered, what covers it: "the finding's own line", "named in Decided", "replaced by the redesign", or "carrier edit" — or "none">
> **Decided:** <the finding's Decided line, copied — or "none">
> **Cases:** <the decider's `CASES` line, and what the fixer's run changed. Try ordinary code that they leave out. For "not tried", trying the rule is the first thing to do. Omit when there are none>
> **Stated intent and Decisions in the code:** <the review's blocks for these files>
> **Counterpart:** `<path>`, version `<branch or tag>`; the fixer cited `<COUNTERPART>`. Omit when the review had none.
>
> Three questions. Does the repro still reach the fault? What worked before the change, on the other routes through these lines, and no longer does? And does the change undo anything the author decided — a line above, the stated intent, a comment? Name what you find for the last two in `CORRECTION`, whatever the verdict.
>
> Run the repro against the code as it is now. **Refuted** means the repro no longer reaches the fault — then `WHY` names the line in the change that stops it. Refuted for any other reason (unreachable, already handled elsewhere) is a different answer: say so in `CORRECTION`.

Apply the verdicts:

- **refuted, with `WHY` naming a line in the change** → `fixed`, unless `CORRECTION` names a decision
  the change undoes: then held.
- **refuted for another reason** → `fixed` too, but the finding was wrong or the fix incidental. Log the
  `CORRECTION` in the discarded file, so the next round's finders look at that code fresh.
- **refuted, and `CORRECTION` gives another trigger, or a fault the change brings** → the finding goes by the
  lines above. What `CORRECTION` gives is a new finding, `from` this one. When the skeptic ran it with and
  without the change, it is confirmed. Otherwise it goes into the ledger as `candidate`, and gets a skeptic with
  L4's. When this one is held, it goes into the L2b question instead: a fix that goes back in meets a skeptic
  again.
- **confirmed** → the repro in the prompt still reaches the fault: the fix did not take. Take it out as
  [loop-take-out.md](./loop-take-out.md) says, since other fixes can share its files,
  one attempt, back to `open`. **Last attempt failed because** says the old test passed while the fault
  remained, so the next test is written from the skeptic's `REPRO`.
- **unsettled** → `open`, and to L2b with what would settle it.

A live check was approved → L7 drives the app, once. A finding that reproduces there is not fixed,
whatever the skeptic said.

### L4. Re-review the round

A fix is new code, so run SKILL.md steps 1 to 7 on **this round's fixes** before they are committed: the working
tree against `<round-k-base>`, which is `git rev-parse HEAD` as the round's first fixer starts. Nothing `fixed` this
round → skip L4, and say so. These parts differ:

- **Always in an agent.** Where step 1 would have you read the diff yourself, spawn one `pr-review-finder`: the
  session that made the fixes is the worst judge of them. Only a round that changed nothing but comments or docs
  goes without, since L3's skeptics read all of it. Once the finder has returned, write
  `round <k>: re-reviewed by <agent id>` in the ledger.
- **The diff includes new files**: `git add -N` them, use `git diff <round-k-base>` for each `...HEAD` diff, then
  `git reset -q`. Name in every prompt the `open` findings whose old edits are still in a file: those get undone,
  so nothing is raised on them.
- **Add to every finder's prompt**: "These are fixes that a review applied to the PR. Look first for what worked
  before them and no longer does, and for a behaviour the PR states that a fix stops from running."
- **Add**, as **In the ledger**: every ledger entry for its files, with its state (`fixed` for one that is with L3's
  skeptics now), and this: "The loop already has these, so this goes before the rule for **Already raised**: report
  one again only when it is marked `fixed` or `dropped` and still happens, or marked `noted`, `adjacent` or `picked`
  and this diff makes it Block."
- **Reuse what L1 kept** instead of rebuilding it in steps 3 to 4b.
- **Skip steps 2 and 6b.** L7 drives the app. L3 ran the machine on this tree, and
  `<scratch>/pr-<n>-baseline.txt` stays the first review's, for verify to compare against.
- **Step 6 applies whole**: each new finding, and each `candidate` from L3, gets a skeptic of its own. Add to its
  prompt: "If confirmed, say in `CORRECTION` whether it also happens at `<start>`." That settles `brought`. One that
  stays unsettled and would only be Noted is `dropped`.
- **Append to `<scratch>/pr-<n>-discarded.md`**, under a `Round <k>` heading.
- **Print no 7d report**, and leave the found log to L8. Findings go to the ledger, and L6 prints one line.

New confirmed findings get new ids (`R2-1`, …) and a concept (SKILL.md **The PR's logs**), and go into the ledger:
the ones that Block as `open` or `author-step`, the rest as `noted`, unless L1 makes them `open`. One the ledger
already holds is new only when every entry for it is `fixed` or `dropped`, and then it is `from` the latest `fixed`
one. Otherwise it keeps its id and its state, except that a `noted`, `adjacent` or `picked` one that now Blocks
becomes `open` or `author-step`, without the `picked` mark, and `from` the finding whose fix did that.

**A chain** is a new `open` finding, `from` one that is itself `from` another. So are three or more new `open`
findings of one round under the same concept, together with the fixes they are `from`. There is one, or a new finding
that Blocks is `from` one marked `chain` → read [loop-chain.md](./loop-chain.md) right after L4: it says whether a
decider gets it or the loop stops.

### L5. Commit the round

**One commit per fixer group**, the fix and its test together, so verify can take one group's fix out by
its commit:

```bash
git add <the group's FILES paths and TEST files from fixed findings>
git commit -m "fix(review): <the group's short titles>"
```

Leave out any file that also holds an `open` finding's hunks, and the other files of each `fixed` finding in
it. A new finding `from` a fix has no hunks yet, so it keeps nothing out. Before adding,
`git status --porcelain` — not `git diff --stat`, which misses new files — must show only what you are about
to add, plus the files you are leaving out on purpose.

Follow the repo's commit convention when it has one (`git log --format=%s -15` shows it), and keep the subject within
72 characters. Nothing that can be committed → say so, and go on.
