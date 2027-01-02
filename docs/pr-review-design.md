# Rules in `pr-review` that look removable

For whoever edits the skill. Each rule here was added because a real run went wrong without it, or measured better than
the alternative. Read the line before you cut or loosen its rule. When you add a rule whose reason isn't clear from its
text, add a line: the rule, then what happens without it. The story of a single run goes in the commit message.

## Levels

- **Only what blocks holds up the merge; the rest is noted once.** One PR got 15 reviews, and all asked for changes. Most
  of their 86 findings were small, and at least nine came from earlier fixes. Sorted by today's definition, 30 to 32 block.
- **A single broken control blocks only when it is what the PR set out to fix or add**, also when an acceptance criterion
  names it. The wording "everything the PR or its issue requires blocks" made 21 or 22 of 27 findings block, where today's
  makes 7 to 9.

## Finding

- **One finder works backwards from the worst outcomes.** It found the same nine faults in each of two runs, where 15 reviews
  had needed until the last to report them all.
- **Its table says what was tried, and "stopped halfway" is a case of its own.** Routes it had called safe without that
  broke in the next run.
- **A route that takes a crafted request is always a candidate.** One that was waved off was a security hole.
- **Finders read, and skeptics run.** A finder and its skeptic once built the same test project for one old bug, and the
  round waited 12 minutes for it.
- **One untested check → go through the whole rule.** Reported one gap at a time, one access rule took four rounds.
- **Finders don't wait for CI.** Three loops held them back 5 to 11 minutes for it, and reading the diff needs none of that.
- **Look for other people's PRs before spending anything.** Five open PRs by colleagues already did parts of a stack that
  had been through more than twenty reviews. The lookup takes about five seconds.

## Skeptics and deciders

- **Findings go through skeptics**, though those refuted only 3 of 99. They mostly correct a trigger, a level or a fix.
- **Findings that one change settles share the skeptic that re-checks it.** With one each, a loop spent 54 skeptics, a
  quarter of its tokens, on reading the same few changes. All 54 said that the fix held, and the finder that re-read each
  round reported every new blocker. They aren't left out: in another loop, they found false errors that it had missed.
- **A rule that settles several findings is tried on ordinary cases first.** One decided by reading broke working code, and
  so did its repair.
- **A stricter check stays silent where it can't tell.** In six of 16 loops, a fix for a missed mistake or a false error
  refused something right that had worked. One took four attempts, until the rule could only remove errors.
- **Findings with one concept go to a decider as one question, fixed ones included.** Fixed one case at a time, the same
  concept comes back in the next round or run. The ones that don't have to be fixed are shown too: one rule was thrown out
  within the hour, when the user picked the two findings it had left.

## The loop

- **Another agent re-reads every round, however small**, and the skeptic on a fix is asked what worked before. In the longest
  loop, 17 of 36 fixes repaired what its own fixes had broken or left half done.
- **When a decider's answer to a chain of fixes brings a blocker, the loop stops.** One loop asked three times, and each
  answer brought new blockers: four rounds and 95 agents, with nothing pushed. The way out was for the PR to promise
  less, which no decider may choose. Of four loops with a chain, the rule stops that one, and one that later converged.
- **The verdict comes before the fixes.** Users waited 84 to 125 minutes to see one.
- **The live check only tries what would block.** Trying 15 confirmed findings took 45 minutes and changed no verdict. It
  stays, since once it was the only pass that saw the app crash.
- **The full test run waits for the last red check.** When they overlapped, it compiled the broken code.
- **General words in an answer cover only what the user had been shown.** Read more widely, they brought an extra round
  that broke something new.
- **Without `loop`, nothing changes before the user has picked it.** A plain review once fixed four things before its report.
- **Under `loop`, a yes covers mistakes in the PR's text and missing tests.** One loop waited 38 minutes for a yes to removing
  three words.
- **That yes also covers the tests that the loop's own fixes lack.** Two loops ended by asking about such gaps, and the user
  picked every one. In one of them, the last answer, round and push were for nothing else.
- **That yes covers wording too, and a late finding when a round follows anyway.** Four loops in a stack listed five such
  findings as optional. Each was then fixed in the next PR, which had nothing to do with it.
- **Look for shells that still run before the report.** An agent that had handed in its report kept one looping for a day.
- **The loop's steps are in files of their own.** As one file, 41,000 characters were read in every loop.

## Step back

- **It takes findings from three runs or rounds.** The evidence for three is thin: only six of 101 PRs had that many runs.
  Waiting for a fourth would miss one of the five known patterns.
- **A concept is narrower than a feature, and wide enough for one redesign.** Narrower names hid a pattern for five more
  runs. Wider ones covered whole features.
- **The redesign is checked against each finding, looked up among the rejected options, and tried.** One that was offered
  without that would have missed 12 of its 23 findings, and broke ordinary cases.
- **A decider's redesign doesn't restart the count, faults that the loop brought count too, and an entry is listed also when
  the report advises against it.** The opposite of each would probably have hidden an entry that the user picked.
- **A redesign of the PR's own code goes in the PR.** Offered as work of its own, it became a second branch that the user
  didn't want.

## The report

- **At most twenty words per sentence, and one sentence after an entry's title.** Without the limit, six small entries
  became 530 words, "a wall of text". The rest goes in the details file.
- **One list, grouped by what to do, with the verdict at the end.** Users read the end first. Findings grouped by kind left
  one asking where to start.
- **✅ only when the PR can be merged this minute.** It stood on a message that said fixes were still being made.
- **Each finding is listed once, and options go by a word, not a number.** "2" was both an option and a finding.
- **How likely a fault is counts, and a closed entry stays closed.** One unlikely bug was recommended three times.
- **Older bugs are offered a branch or an issue, never a place in the PR.** Such offers made one stack of PRs grow.
- **An edit may not make the PR's description longer.** One grew from 3,900 to 9,200 characters over eight edits.
- **A message needs news.** One loop sent 108, many of them one per agent.
