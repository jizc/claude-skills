# Loop step L8: report, then deliver

Step 7d's details file and report **for the whole PR as it now stands**: `<fixed-point>` → `HEAD` in the facts row. After
fixes, also `<k> rounds · <n> fixed, <b> of them from the loop's own fixes · <c> commits · +<a> −<d> lines`, with every
round counted, those on top of the cap too, and the lines from `git diff --shortstat <start>..HEAD`, and `verify **passed** at <sha>`. The message says the same in one line (report.md, **The ending**). It is the whole report under `/pr-review loop`, and otherwise the shorter one that report.md gives for after an answer: "the report" below means either. What the loop adds:

- **Fixed by the loop · <n>** — a section in the details file: one bullet per fixed finding, its plain-language title, then:
  - `↳ <commit short sha> · <the fixer's CHANGE sentence>`
  - `↳ test: <TEST> · red → green`, or `↳ ⚠️ no test — <why>` when a claim went without one, or
    `↳ no test needed — <what the fixer's RED names>` when there was no claim
  - `↳ done: <PR text changed, or base merged at <sha>>` instead of those two, for an author's step
  - `↳ counterpart: <path:line> · <what it does with the new value>`, or `↳ ⚠️ counterpart not read`, when
    the fix crosses a boundary
  - `↳ changes the author's line: "<what it said>" · decided: <decision>`, or `· covered: <by what>`, for
    every author's line it rewrote except a carrier edit
  - `↳ decided: <decision> · basis: <basis> · still goes wrong: <COST>`, for every **Decided** line. Leave out a `COST` of none. One that
    still goes wrong is also an entry under **Fix too** in the report, as *Ruled fine*, so it can be overruled
  - `↳ live check: failed first, because of <the suspected part> · passed without it`, when verify.md V3 repeated
    it. A premise point gets the same line, under **Not checked**

  Above about 15 fixes, write one line per area instead, with its commits. The lines that carry a decision or a
  warning stay, each on its own.
- **Change before merge** — everything still `open` or `author-step`, with its **Decided** line.
- **Decided for you** — also every `ruled-fine` decision from L2b. One marked `brought` names the commit
  that brought it, and what worked before.
- **Needs your decision** — every `escalated` question, and every `stuck` finding with the reason each
  fix failed, in one line each.
- **Noted** — every `noted` finding, from the first review and each round. One marked `brought` names
  the commit that brought it, and what worked before. A `picked` one that came back says why it was not fixed.
  Others that the user has turned down in this run are only counted, in the details file.

The verdict is **Approve** only when nothing that Blocks is left — `open`, `escalated`, `stuck` or
`author-step` — and the tree is proved: verify passed at the commit being reported, or nothing was
committed and the PR is **already green** (L1). Otherwise **Request changes**, and the reason names what
is left, or what the fixes broke.

**Take every `fixed` or `dropped` finding's line out of the noted log and the waiting file**: if the fault
ever comes back, it is news. Do it again after the answer, and put back the line of one that is `noted` again.

**Before you print it**, in this order, so that it can say how these went:

- **Push, if the user already said yes**, on their own branch, when verify passed, nothing that Blocks is left but an
  `author-step`, and item 2 of the numbered list below has nothing to ask. Search the ledger for `brought` to know:
  one that is neither `fixed` nor `dropped` holds the push. Then [deliver.md](./deliver.md)'s **Closing** push, description and record.
- Write the ledger's last state into the discarded-reasoning file, and again after
  the answer when it changed a state. Stop a live check's app, but keep its harness and scripts in `<scratch>`: an
  answer can start another round.
- Stop what this run left running. An agent that has handed in its report stays open while a shell it started still
  runs, so go by the session's list of tasks and shells, its agents' included, and not by an agent's status.
- Move the lines still waiting into the noted log (SKILL.md **The PR's logs**), and add to this run's part of the
  found log what the loop confirmed since 7d, except `adjacent` and `dropped` findings, each with `· round <k>`.
  Mark each `ruled-fine` one `stays`, and each `escalated` one that Blocks `asked`. Do it again after the answer.
- **After a push, start the CI watch, and print the report without its result.** Start it as verify.md **Pushed**
  says, in the background and awaited nowhere, a script included. CI can take longer than the whole last round, and
  the user is waiting for a report that is ready. Its end starts a turn of its own, for the
  report's title line and 👉 section alone.

**Then print it.** Its entries, and the questions in its 👉 section, cover the choices
below that apply, each in the group and the words report.md gives it. None applies → ask nothing:
do what **After the answer** says first, and end the turn with the report. Of what is `open` now, the rounds an
answer starts fix only what the answer names. A chain's answer that failed is asked about, and its answer applied, as
[loop-chain.md](./loop-chain.md) says, in place of 1 to 4 for its findings:

1. **Needs your decision** items — an answer that accepts the code as it is makes its item `ruled-fine`. The
   others become **Decided** lines, each item's `REPRO` from `<scratch>/pr-<n>-repros.md` becomes its Repro
   (a `stuck` finding keeps its own), and the loop runs again from L2, same ledger, two more rounds, every
   finding's attempts back at 0. One marked `not this PR's` first gets its place, as deliver.md says; only a
   fold goes to L2.
2. **A verify failure the loop caused** (verify.md's **No round left**), a `picked` fix that did not work in the
   app, or an `open`, `noted`, `ruled-fine`, `escalated` or `stuck` finding marked `brought` — revert the named
   commit, keep it, or one more round that fixes the fault, however many have run. Keeping it takes the mark off one
   that is `noted` or `ruled-fine`. A revert puts that commit's other findings back to `open`, or a `picked` one to
   `noted` or `adjacent`, before the verdict is restated. One of them marked `brought` is asked about the same way
   before any push. One more round runs from L2, same ledger, with the fault as `open`, marked `picked` unless it
   Blocks, and the user's answer in place of its **Decided** line.
3. **Step back** entries — the redesign here, on this PR's branch, a smaller scope, an issue for a redesign of older code
   or a fix in the other system, or carry on with the design as it is. deliver.md says which to offer. Here, it runs one
   more round, however many have run, as L1 says, with its skeptic and re-review. The others are work outside the loop,
   and so is what they would replace. Log the answer (SKILL.md **The PR's logs**).
4. **Anything else still `open`** — from L2, same ledger: fix once is one more round, fix until green up to three.
5. **`author-step`** items — take the action, as L1 says. Taking in the base is one more
   round, however many have run. Read author-step.md before you offer it: in a stack it takes a force push.
6. **Noted** items — fix any here. **Worth its own PR** items — an issue, or
   a branch of its own when the user asks for one. Folding one in here is the user's idea, never offered. A
   **Noted** pick or a fold joins the ledger as L1 says, one a decider returned with its Repro and **Decided** line from
   `<scratch>/pr-<n>-repros.md`, and runs from L2, however many rounds have run: fix once is one more, fix until green up to three. One
   that only changes comments or docs goes by deliver.md instead.
7. **The push**, and the PR's description after it — on the user's own branch, when verify passed and no answer has
   named it yet. The offer to write the description from scratch is an entry of its own, when deliver.md **Closing** calls for it.

An overrule of anything in **Decided for you** or a Fixed-by-the-loop decision is handled like 1, and
logged as deliver.md says.

**After the answer**, restate the verdict, then do what is left of deliver.md's **Closing**: the push; the
comment or short note if that was chosen, otherwise, on somebody else's PR, offer it once; the PR's description, on a
yes; the record. Push only if **verify
passed**, nothing that Blocks is left but an `author-step`, and nothing is marked `brought`: on the user's branch, whatever
the answer added or made green, under the same yes; on someone else's, after asking once, there. After a push, verify.md's **Pushed** gets
the last word: red CI is a verify failure, one more round if the cap allows, otherwise the verdict is
restated as not green. The message ends with the 👉 section, as things are now.
