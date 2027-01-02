# The fix loop

Every code fix in this skill goes through this loop: rounds of fix, prove, re-review and commit (L2 to
L6), then one **verify** of the whole PR (L7). Only verify makes it green. The main session runs every
step and fan-out; fixing and proving go to agents, since whoever wrote a fix is the worst judge of it.

**The round cap.** Fix once: **1**. Fix until green (`/pr-review loop`, or chosen at step 8): **4**. Two kinds of
round come on top of it:

- one **repair round**: L2 to L6 once more, only for what the loop's own fixes brought (`brought`, L1), when that turns
  up in the last round or in verify. The user should not get a commit back with a new fault in it;
- one for an **answer that came while a round ran**, for what it names. General words, like "fix the small ones too",
  name the findings the user had been shown by then. Any other that turns up later is `noted`, for the report, unless
  L1 takes it in.

**Every pass that commits a code fix is a round**, a two-line one too: it has a number, a fixer, and all of L2 to L6.

**No round follows** once the cap is reached and none on top of it is due, or once a finding that is not `picked` has
failed two attempts; for a `picked` one, when it has failed two itself. In the last round, go by that until one on
top turns out to be due. None follows either once a chain's answer has failed ([loop-chain.md](./loop-chain.md)), even
one that is due. Steps below name what changes then.

**The user says to stop looking** ("just fix what's open") → from then on leave out L4's finders and
verify's V2. Every other check stays, the skeptic for each `candidate` too. What was left out goes under **Not checked** (report.md, **The ending**).

**The steps live in files of their own**, each read whole when its step starts: [loop-round.md](./loop-round.md) for L2 to
L5, [verify.md](./verify.md) for L7, [loop-report.md](./loop-report.md) for L8. After a long round, read the file
again: these are the exact rules, and a memory of them isn't.

### L0. Preflight

Under `/pr-review loop` it already ran at step 1: go to L1. Chosen at step 8: read
[loop-preflight.md](./loop-preflight.md) and run its checks, then L1.

**Scripts.** `<skill dir>` is the base directory the skill was loaded from. Four scripts do the
loop's git work, from the repo root:

- `bash <skill dir>/scripts/hold.sh out <patch> <files…>` saves the files' changes to `<patch>` and
  takes them out of the tree, new files included. `hold.sh in <patch>` puts them back and fails loudly
  if they do not re-apply. `hold.sh drop <files…>` takes them out and keeps nothing.
- `bash <skill dir>/scripts/authors-lines.sh <PR base> <start> -- <files…>` prints every author's line that
  the working tree removes or rewrites, with its blame. Nothing printed means none.
- `bash <skill dir>/scripts/tree-id.sh [<rev>]` prints the tree id of the working tree, new files
  included, or of `<rev>`. Equal ids are identical trees.
- `bash <skill dir>/scripts/fixer-tree.sh add <path>` makes a second working tree, with the uncommitted fixes
  copied in. `fixer-tree.sh back <path>` brings back what a fixer changed there and removes it.

### L1. Set up the ledger

**First tell the user where the PR stands**, unless 7d's full report is on screen: the report's title line with 🔧, the verdict, the titles
under **Change before merge**, any **Step back** entry, one line each, and how many are Noted. When nothing Blocks,
say so, and that the PR is ready once the rounds to come have fixed the Noted findings. Print it when this step's
deciders or L2's fixers are running, as the message that ends the turn: what they return starts the next one.

**Keep the review's intent brief, standards digest, usage map, Decisions in the code and counterpart.**
Every round reuses them.

**Keep a ledger** in `<scratch>/pr-<n>-loop.md`, one line per finding for the whole loop: `#<id> · path:line ·
<title> · <state> · attempts <k>`, with its **Decided** line when it has one. Ids are `R1-1`, `R1-2`, … and
never change. A finding that came out of a fix, whichever step found it, is marked `from <id>`: the finding
that fix was for. Mark it `brought` too when something that worked at `<start>` no longer does: the commit
that holds `<id>`'s fix brought it. A message or a hint that is wrong about something that failed at `<start>` too
is not `brought`. The loop repairs what it broke: a `brought` finding that is only Noted goes in as `open`, marked
`picked`, until the repair round has run. Each finding starts in the state its report section gives it:

- **Change before merge** → `open`: this is what the loop fixes. One that no fixer can cure, a merge
  conflict or a false claim in the PR's description, → `author-step`.
- **Decided for you** → `ruled-fine`. **Needs your decision** → `escalated`: nobody in the loop decides it.
- **Noted** → `noted`. **Worth its own PR** → `adjacent`. Both stay out, except the Noted ones the user
  picked and the older ones they folded in: those go in as `open`, marked `picked`. An older one that an earlier run
  listed is looked up again first, as SKILL.md 7c says. With a yes to preflight's question about small
  findings, so does every `noted` finding of this PR: a bug, a missing or weak test that a harness in the repo can run,
  clumsy wording, a broken rule. One that has failed two attempts waits for a pick by number. So does one that a later
  step turns up, unless other findings already call for another round: then it joins that round. Two kinds call for a
  round themselves: a `brought` one, and, with that yes, a missing or weak test that L4 finds for what the loop's own
  fixes changed. When L4 finds it in a round that changed only tests, it waits.

Later steps add `held`, `fixed`, `stuck`, `dropped`, and `candidate`: claimed, with no skeptic's verdict yet.

**An `author-step`** skips L2, spends no attempts, and waits under **Change before merge** with the exact
action as its **Fix**: merge the base, or the sentence to change. A Noted one that no fixer can cure stays
`noted`, with its action. An answer that covers it (report.md **Reading the answer**) is the request to take it: read
[author-step.md](./author-step.md) and do it now, before L2. On the user's own PR, a yes to preflight's question
about its description is such an answer for every finding about the PR's text, also a Noted one: correct the sentence
now, whether or not anything gets pushed. Writing the whole description from scratch still waits for a pick.

**A `picked` finding never holds up the verdict.** One that is still unfixed when no round follows goes
back to `noted` or `adjacent` with the reason, and its fix comes out, **own hunks only**
([loop-take-out.md](./loop-take-out.md)). So does the fix of one that
brought a fault that Blocks, when that fault is still there and no round follows. One that verify found waits for the
user's answer instead (verify.md **No round left**).

**A Step back redesign the user picked** goes in as `open`, marked `picked`, with its *ask* as the **Fix**. They have
decided to do it, so its decider settles only the shape. The `open` findings it replaces join its fixer's group, and
their Repros are its Repro. With none, it has no claim of its own: the tests that guard the concept stay green, and its
skeptic's claim is that the faults the found log lists under the concept can still happen. When it fails, it is a **Step
back** entry again, with its answer taken out of the found log.

**Settle the shape before L2**, also in a round that L8's question starts, so that round can fix it. Run
[decide.md](./decide.md) on an `open` finding, and apply the answer as L2b does, when any of these holds:

- its **Fix** names more than one shape, or it is a **Step back** redesign, and it has no **Decided** line;
- it has no **Decided** line, and its **Fix** lists by hand the cases it covers, or it shares its concept (SKILL.md
  **The PR's logs**) with two or more others: `open` ones that have none, or ones already fixed, in the ledger or in
  the found log. Ask one question for the whole group, and say how each fixed one was fixed: which one rule would make
  them all impossible? The answer is the **Decided** line of each `open` one, with its `CASES`;
- its **Fix** removes or rewrites an author's line that is not covered, as
  [loop-authors-lines.md](./loop-authors-lines.md) defines both. Blame the lines it would change:
  `git blame -s -l <PR base>..HEAD -L <line>,+<count> -- <file>`. The options are "keep the author's line"
  and the fix. When the fix stands, quote those lines in its **Decided** line, which covers them. A choice
  already made stands: quote the lines, ask nothing.

**Show each of these deciders the concept whole.** Its `noted` and `adjacent` findings go in the question too, as ones that
don't have to be fixed: of two rules about as small, the one that settles them as well is better, since a later pick would
otherwise replace this fix. Once the fix is proved, run their Repros. One that no longer happens becomes `fixed` with it.

**Nothing `open`, and no base merge just marked `fixed`** → skip to L8. The PR is **already green** when its
build and tests are, and no `escalated` or `author-step` finding Blocks.

### L2 to L5. One round

Read [loop-round.md](./loop-round.md) and follow it: fix (L2), decide (L2b), prove (L3), re-review (L4), commit (L5).

### L6. Converged, stuck, or another round

**An answer that came while the round ran** goes into the ledger first, as L1 says.

**Converged**, and on to L7, when all of these hold:

- no `open`, `held` or `candidate` finding left, and none that Blocks is `escalated`, `stuck` or `author-step`;
- build and tests pass on the last commit;
- `noted` findings, however many, call for no round. When the yes to preflight's question about them came since,
  apply L1's rule first.

**Stop, not green**, when it has not converged and any of these holds:

- a finding that is not `picked` has failed **two** attempts since the last answer → `stuck`;
- the round cap has been reached, and no round on top is due: no answer waits, and the repair round has run or no
  `open` finding is `brought`;
- nothing is `open` or `held`, and a finding that Blocks is `escalated`, `stuck` or `author-step`;
- a chain's answer has failed.

A stop still goes through L7 when any round committed: the report must say whether those commits broke
anything.

Otherwise, back to L2 with the `open` findings. A `held` fix still waiting on a decision, or one L3 left
unsettled, skips the fixers and goes to that round's L2b.

Say one line per round as it ends, in the user's terms:
`Round 2: fixed 3 of 4, 1 new finding from the re-review, build green.`

### L7. Verify

Read [verify.md](./verify.md) and follow it, at the last round's commit, with `<start>` from L0 and what
L1 kept from the review. The fixed findings' `TEST` lines are what V1 looks for in the suite's output.

- **Passes** → **green**, when the loop converged. On to L8.
- **Fails, after a converged loop with rounds left**, or a repair round for what a fix brought → every failure goes
  into the ledger as `V<k>-<n>`, `open`, marked as L1 says. One that is `from` a finding marked `chain` → read
  loop-chain.md, since the loop may stop here. Otherwise the loop goes on from L2, with the rounds it has left.
- **Fails with no round left, or after a stop** → verify.md's **No round left** finds the cause and reports it.

Say one line when it ends: `Verify: build and 412 tests green, 6 fix tests green, fixes read
together — no regression.` or what failed.

### L8. Report, then deliver

Read [loop-report.md](./loop-report.md) and follow it, also when nothing was fixed.
