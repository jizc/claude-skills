# claude-skills

Personal Claude Code skills, packaged as a plugin marketplace so they can be installed on any
machine instead of hand-copied into `~/.claude/`.

Private repo — installing needs a `git` that can clone it (the `gh` credential helper is enough:
`gh auth setup-git`).

## Install on a new machine

```
/plugin marketplace add ChrisColeAttensi/claude-skills
/plugin install chriscole-skills@chriscole
```

Then restart Claude Code. `/chriscole-skills:pr-review` (and `/chriscole-skills:pr-review loop`) and the subagents it spawns are
available everywhere, in every repo, as are `/chriscole-skills:pr-review-profile`, which writes or
updates a repo's review profile, and `/chriscole-skills:status-update [since]`.

To pick up later changes: `/plugin update chriscole-skills@chriscole`.

## Layout

One plugin, `chriscole-skills`, holding everything. Skills are namespaced by **plugin** name, not
marketplace name, so a skill here is invoked as `chriscole-skills:<skill>`. That is also why new
skills go inside this plugin rather than beside it: adding one needs no new install on any machine.

| Path | Contents |
|---|---|
| `plugins/chriscole-skills/skills/pr-review/` | The `pr-review` skill. Its fix loop lives in `reference/loop.md`: fix what blocks, test-first, in subagents, prove each fix, re-review, then verify the whole PR before calling it green — one round on "fix", or until green with `/pr-review loop`. |
| `plugins/chriscole-skills/skills/pr-review-profile/` | The `pr-review-profile` skill: explores a repo, asks what only you know, and writes the profile `pr-review` loads at its step 0, with every line proven. Where a profile exists, it proves that one, looks for gaps and edits it in place (`reference/update.md`). It reads what a profile can say from `pr-review`'s own `SKILL.md`, so the two ship together. |
| `plugins/chriscole-skills/skills/status-update/` | The `status-update` skill: your PRs and commits in the current repo since the last run (or a date), ranked by impact for a non-technical update, with each item's release tag and the flags or claims it hides behind. `scripts/collect.sh` gathers the facts and keeps the last-run marker in the git common dir. |
| `plugins/chriscole-skills/agents/` | `pr-review-finder`, `pr-review-verifier`, `pr-review-live-checker`, `pr-review-decider` and `pr-review-fixer` — the subagents pr-review spawns. They move with the skill; the skill is broken without them. |
| `scripts/release.py` | The conventional-commit check and the release bump, run by the two workflows in `.github/workflows/`. |
| `scripts/review-stats.py` | Cost and latency of one `/pr-review` run, read back from its session transcript. Per-agent turns, tokens and minutes. |

## Editing a skill

Edit here and open a PR. Don't bump `version` by hand: releases are automatic.

- **Commits must be [Conventional Commits](https://www.conventionalcommits.org/)**
  (`feat(pr-review): …`, `fix: …`). The `conventional-commits` check fails a PR with any commit or
  PR title that isn't one, and `main` requires that check to pass.
- **Every push to `main` releases** (`.github/workflows/release.yml`, `scripts/release.py`). The bump
  comes from the commits since the last `v*` tag: breaking (`feat!:` or a `BREAKING CHANGE:` footer)
  is major, `feat` is minor, `fix`/`perf`/`refactor`/`revert` are patch, and any other type that
  touches `plugins/` is patch too, since an unbumped change never reaches an install. `docs`/`ci`/
  `chore` outside `plugins/` release nothing. The workflow writes the version into both manifests,
  commits `chore(release): X.Y.Z`, tags `vX.Y.Z` and publishes a GitHub release.
- Preview the next release locally: `scripts/release.py release --dry-run`.

Machines with auto-update pick it up on the next start; otherwise
`claude plugin update chriscole-skills@chriscole`.

Do **not** also keep a copy in `~/.claude/skills/` — two definitions of the same skill name
collide. If a machine has an old hand-installed copy, delete it after installing the plugin.

## Adding a skill

Drop it in `plugins/chriscole-skills/skills/<name>/SKILL.md`, agents in
`plugins/chriscole-skills/agents/`, and open a PR with a `feat:` commit.

A separate plugin is only worth it for something you'd want to install or disable on its own; it
gets its own namespace prefix and its own entry in `.claude-plugin/marketplace.json`.

## Renames

`renames` in `marketplace.json` maps a former plugin name to its current one so installed machines
migrate themselves. `pr-review` → `chriscole-skills` is there from the v1.0.0 naming, which
stuttered as `pr-review:pr-review`.

## pr-review: why it splits finders

Measured on one 14-file PR, against a single-finder run of the same diff: three finders cut the
critical path from 23.6 to 10.0 minutes (finding alone, 22.6 to 8.4) and found six confirmed
defects against three, for about 1.4x the tokens. Each finder still reads the siblings it needs, so
turns go up, not down. The split buys latency and recall, not economy. Agents also do not batch
tool calls: over 87 finder calls under an explicit batching rule, none were batched.

## pr-review: why findings have two levels

One PR in a .NET desktop app, a large redesign of an internal release tool, got 15 full reviews. Every one of
them asked for changes: 86 findings between the reviews and their fix loops. Most were small, and at least nine
came from earlier fixes. So a finding now either blocks the merge or is noted once.

Four agents sorted those 86 by the definition in `SKILL.md`, without seeing which run each came from. The first
two marked 42 and 41 as blocking, counting every release note that went out with old wording as something that
can't be undone. With that settled in the definition, the next two marked 33 and 36, and agreed on 83 of the 86.
Three of the 15 runs had nothing that blocks.

A run of the loop on another PR then showed that a single broken control could fit both levels. So a feature
now has to fail as a whole to block, and a single control or side case blocks only when it is what the PR set
out to fix or add. Four agents with that wording marked 30, 31, 31 and 32 of the 86. Four more sorted 27
findings from a PR with over 30 acceptance criteria, and marked 7, 9, 9 and 9. They also got 16 made-up cases
right, each with an answer decided beforehand. In a later run, the main agent let an acceptance criterion turn
two small bugs into blockers, so the definition now says that being listed as one isn't enough. Two agents per
set sorted them again with that sentence added: 30 and 31, 7 and 9, and every made-up case right.

Two other wordings were tried and left out. One said that anything the PR or its issue lists as required always
blocks: it marked 21 or 22 of the 27, since a long checklist turns nearly every finding into a blocker. The
other spelled out "even a single control", and one of its two agents marked 45 of the 86, reading every promise
in the PR as a requirement.

## pr-review: why a report can say step back

Blocking on less doesn't help when the findings are real and keep coming from one design choice: each run fixes
what it finds, and the next finds more of the same kind. No run could see that, since nothing remembered what was
fixed. So every run now logs its findings by concept, the part of the design they come from, and the report asks
about a concept once three runs have found something in it.

The rule was replayed over old findings, titles and paths only, by two agents per PR that saw one run at a time. On
three PRs that kept getting findings, a sort by hand had named five patterns, and the run where each came up for
the third time. Three of them came up within a run of that with both agents. One was split into several concepts,
the first in the expected run and the rest four or five runs later. The fifth came up in the expected run with one
agent, and three runs later with the other.

Of 101 PRs with review logs, only six had three runs or more, so elsewhere the rule can't fire. The other three
of the six merged. One stayed quiet with both agents, one spoke up with one of the two in its last run, and one
with both in its last run. That is thin evidence for three runs as the limit. Waiting for a fourth would quiet one
more of those, but it would miss one of the five patterns with both agents and show others later. A needless entry
costs a few lines, since it never moves the verdict.

Two earlier wordings of "concept" were tried. One gave names so narrow that a pattern due in run 5 came up in run
10. The other let names widen until they covered a whole feature, and a merged PR that now speaks up with one agent
did so with both. The wording was adjusted on these same findings, so another PR could sort differently. The last
edits to it came after the replays. So did the limit of three entries, since one run had five, and logging the
user's answer.

## pr-review: what eight real runs changed

On one day, eight runs in five repos were read back from their transcripts, each by an agent that compared it with
the text it ran on. No verdict was clearly wrong, but the same costs came back:

- **The loop's own fixes break things.** A fix that broke a working feature passed its skeptic and a re-review that
  the main session did itself. So another agent reads every round, however small, and the skeptic on a fix is also
  asked what worked before. Faults that turn up in the last round get one repair round.
- **Waiting for the live check.** In three runs, 45 minutes went to trying 15 findings that skeptics had confirmed,
  and no verdict changed. So it only tries what would block. It stays, since in one run it was the only pass that
  saw the app crash.
- **Nothing to see until the end.** Four runs fixed for 84 to 125 minutes before the user saw a verdict. The loop now
  starts with it.
- **"Safe" that nobody had tested.** The backwards finder called three routes safe that the next run broke, in code
  that hadn't changed. Its table now asks what was tried.
- **One cause, many patches.** In four runs, one design choice was behind most of the later findings. Three open
  findings with one concept now go to a decider as one question.

Skeptics refuted 3 of the 99 first findings. They still earn their place, mostly by correcting a trigger, a level or
a fix. The changes were traced through the text with the runs' own cases.

The day after, two loops of two and three rounds ran on the new text. Both ended in an Approve with green CI, and showed four more costs:

- **A question nobody saw.** A **Step back** entry stood in the middle of the report, and the last sentence called it
  "1". The user answered the rest and found it later. So the report now ends with a short block: what the run did, what
  nobody checked, and a line for every open choice.
- **One old bug held up everything.** A finder built a test project to measure a fault older than the PR, and its
  skeptic built the same one again. The round's only fix waited 12 minutes for that. Finders now read, and skeptics run.
- **Nine minutes before the first finder**, spent on seeing the PR's tests fail on the old code. That check now gets one
  try and two minutes.
- **CI that ended green too early.** A deployment was done before the test runs had started, so the watch stopped.
  `watch-ci.sh` waits for the workflows that ran on the commit before.

The next loop on one of those PRs ran with these four in place. Its first verdict came after 15 minutes, where the one
before had needed 40. It also found a blocker that the run before had passed over, and showed why:

- **"Failed" was read as "did nothing".** The backwards finder had tried "an earlier step failed" on that route and
  called it safe. The step had failed halfway, with part of its work saved. Stopping halfway is now a case of its own.
- **A route got a reason of its own.** Another was "not reported", since it takes a crafted request. The next run
  proved it as a security hole, wider than first thought. Such a route is now always a candidate finding.
- **The PR's description kept growing**, from 3,900 to 9,200 characters over eight edits, with a line for most fixes and
  tests. An edit may no longer make it longer, and past 5,000 characters the report offers to write it from scratch.

A plain review with `yes` in the command also fixed four small things before it had shown a report. And offers to fold in
older bugs are what made one stack of PRs grow. So without `loop` nothing changes before the user has picked it, and an
older bug is offered a branch or an issue, not a place in the PR.

The next PR's loop approved after 50 minutes and found no fault in the code, only missing tests. It showed four more costs:

- **One gap at a time.** Every fix was a missing test for the same access rule. It took three rounds, and one more that the
  user asked for, to cover every kind of record. A finder now goes through the whole rule before it reports one gap.
- **A true description that nobody needed.** It passed as "still true", and the user then had it cut from about 4,500 to
  2,900 characters. So being true is no longer enough: a part has to help somebody approve or merge.
- **An unlikely bug, recommended three times.** It took a crash in the middle of a restore, and the user turned it down. How
  likely a fault is now counts, and a line that an answer closed stays closed.
- **A false red.** The full test run overlapped with a red check, and compiled the code that the check had broken.

The reports after that listed each open finding twice: in its section, and again under **Still open** at the end. One
listed four a third time when CI ended, three of which the user had already left out. So a numbered entry is now the
offer itself, and the end only says which to take.

One of them offered a redesign of the PR's own code only "as work of its own". The user picked it, and got a second
branch they didn't want, with a commit that no other agent had checked: "I can't manage so many branches". So a redesign
now goes in the PR, as a round of the loop, and a new branch is made only for an older bug, when the answer picks it.

The longest loop so far ran for 3 hours and 20 minutes on a PR of 1,200 lines, and ended in an Approve with green CI. Of its
36 fixes, 17 repaired what its own fixes had broken or left half done:

- **A rule decided by reading.** One rule had to settle five findings, and the decider had been told not to build. The rule broke
  ordinary methods, and so did its repair. The third was compiled and run on about 2,000 methods before it was chosen, and
  it held with small repairs. So a rule for several findings is now tried on ordinary cases first.
- **Compared too late.** From the second round, fixers ran the same cases on the old build and the new one, which is what
  told new faults from old. The cases now come with the rule, so the first fixer runs them too.
- **"Fix the small leftovers too"** meant five findings that the user had seen. The loop took it to cover later ones as well.
  That round broke something new, and needed another. General words now cover only what had been shown.
- **A report that hid the work.** It said 6 rounds where 8 passes had committed, and nothing about the 631 lines added. The
  report now gives both.
- **108 messages**, many of them one per agent. A message now needs news.
- **A redesign that didn't fit.** The report asked whether to parse each suggestion and drop those that fail. That could not have
  caught 12 of the 23 findings it was built on, it broke ordinary cases, and a decision in round 1 had rejected it. So a
  **Step back** redesign is now checked against each finding, looked up among the rejected options, and tried. Three
  stricter rules were left out, since each would probably have hidden an earlier entry that the user picked: restarting the
  count when a decider redesigns, dropping an entry the report advises against, and not counting faults the loop brought.

Then a plain review with one blocker and six smaller entries gave a report too long for one screen. The user read only the end, since
that part repeated the verdict and looked like a result of its own: "I don't know where to start and I don't know what
to act on, in what order". The findings stood under what kind they were, and what to do about them came in the last
sentence. So the report is now one list, grouped by what to do and numbered in that order. Causes, repros and
evidence moved to a file, and the verdict is worded once, at the end. **Fix once** and **fix until green** are listed there again,
after an earlier cut had left them as half a sentence. Issues, pushing and the bigger fixes happen only when the answer names them.

The first reports in that shape offered "**2**: add the line to the PR's description" among the options, which read as a
second option 2 beside finding 2. That finding stood under **Fix now**, and "fix once" didn't cover it, so the user's
"fix once, push" dropped it. Now a fix choice covers all of **Fix now** except merging the base, and every option goes by a
word.

Two more loops were started with `yes` and still asked. One found only that the PR's description named a stack that was gone,
and waited 38 minutes for a yes to removing three words. The other left out two missing tests, though the report recommends
such fixes, and the user picked both, as in the loop before. So under `loop` a yes now covers mistakes in the PR's text and
missing tests from the first review. A description is still rewritten from scratch only on a pick, since that replaces the
author's whole text.

`loop.md` had grown to 41,000 characters, all of it read in every loop. A round, the closing report and three rare cases now
have files of their own. Seven situations were walked through by fresh agents on the old text and the new, with the same
decisions. Both texts also left three things open, which are now settled: a fixer is told which good fix in its files to
keep, a reworded comment no longer holds back the whole fix, and a test that breaks in the last round takes its fix out.

A prompt audit then took out the limit of twenty words per sentence, as dated. The next loop's report was about 530 words for
six small entries, and the user called it a wall of text. The limit is back, and an entry now gets one sentence after its title,
where it had up to three. **These limits are there on purpose**: the rest goes in the details file, for "explain 3".

## pr-review: why it looks for somebody else's PR first

Over a week, one author's stack of canvas fixes got over twenty reviews. Then it turned out that five open PRs by two
colleagues, each with a ticket, already dealt with parts of it, and four PRs of the stack were closed. All five had been
opened before the stack's first PR. Three of the overlapping fixes were older bugs that a review itself had listed as
**Worth its own PR**, and that the user then folded in. Two later reviews had the colleagues' PRs on screen, and one
called one of them "the sibling PR", but nothing told them to say so.

Listing the open PRs that change the same files takes about five seconds in that repo, with 119 open PRs. For the three
PRs that overlapped, every match was in the first four. For three small fixes that overlap with nobody, the list
was empty or held only PRs that a title rules out. Two fresh agents then followed the new step on real branches. One
flagged exactly the three PRs that overlap with its branch, and the other rightly flagged none. So a review now looks before it spends anything, and again before
it offers an older bug.

## pr-review: why one finder works backwards

On the same PR, the backwards finder got the code from the second review and five outcomes to trace. Run twice
on the text in `reference/backwards.md`, all but a later clause on when to open the patches, it found the same
nine faults both times. The 15 reviews had needed
until run 15 to report them all, among them a held Enter key that publishes without a confirmation, and two
ways to leave users in a restart loop. Each run took over 5 minutes and 298k to 352k tokens.

It missed one it was meant to find: pressing Ctrl+Enter twice also publishes, and both runs called that route
safe. An earlier wording found it, once, and missed the restart loops. The wording was changed after that run, so
the restart loops are not a blind test. The findings were matched against the later reports by hand, not run
through skeptics.

## pr-review: which model runs which agent

`pr-review-live-checker` runs on Sonnet. Against planted bugs with known answers — dummy mode
(3 runs each) and a real staging project (2 runs each, read-only) — Opus and Sonnet both got
every premise point and every finding right (24/24 premise points, 35/35 findings each), at about
the same tokens and slightly faster for Sonnet. Haiku, run once, reported a false repro
(it never checked the search box held what it typed) and used 2–3x the tokens. Both Opus and
Sonnet mislabelled the overall premise verdict until `partial` was defined in the agent.

`pr-review-verifier` stays on Opus. Replaying 29 past claims at their commits, with a blind Opus
judge on disagreements: Opus 28/29, Sonnet 26/29, Haiku 25/29 — Haiku's misses dismissed real
bugs, and it used about 2x the tokens. Sonnet's gap is within noise at this sample; rerun with a
larger one before moving it.

## pr-review: why the live check has a budget

Measured on one wizard flow, before the live checker moved to Sonnet, against the same
claim with no budget: 34 screenshots to 1, 73 tool calls to 49, 7.9 minutes to 4.1. Both runs
reached the same verdict on all three points. The screenshots were the spend; the wandering was
the latency.
