# A chain of fixes

Findings that keep coming from the loop's own fixes. loop-round.md L4 says what counts as one. A decider
answers a chain. When the fix that it chose brings a new blocker, the loop stops and asks the user.

## Did the last answer fail?

Check this first. It did when a new finding holds all three: it Blocks, it is `from` a finding marked `chain`, and it
doesn't happen at `<start>`. Look that last one up, since the `brought` mark can be missing.

- **Yes** → [stop](#the-answer-failed-stop).
- **No, or nothing is marked `chain`** → a chain goes to a decider. Anything else is an ordinary finding.

## Ask a decider

When a round follows, the chain goes to L2b before any fixer gets it, as one question, with every **Decided** line in
the chain and these options: a different shape, a narrower one, one simpler rule that replaces the chain's fixes and
decisions, keeping the fault when it is only Noted, or taking every fix in the chain out. Mark every finding in the
chain `chain` in the ledger, the `fixed` ones that it grew from too.

- **A simpler rule** → the new finding stays `open`. Its **Decided** line names the fixes the rule takes out, and any
  of their tests that assert a replaced decision. The fixer changes those tests, and each still runs its finding's
  Repro. The earlier findings stay `fixed`: their tests show that the rule stops them too. In the report and in V2's
  list, the rule's commit, change and **Decided** line replace theirs.
- **The fixes come out**, **own hunks only** ([loop-take-out.md](./loop-take-out.md)) → each finding that isn't `from` a fix is `stuck`, and takes over the Repros
  of those `from` its fix, and why each fix failed. Those are `dropped`.

## The answer failed: stop

The approach is in question now, and a decider can't settle that: it is bound by what the PR and the profile promise, and
only the user can promise less. So no round follows, whatever is left or due: rounds under the cap, the repair round,
an answer that waits. This holds with nobody there to answer, too.

**The chain's fixes stay in**, those of `picked` findings too, since the user's answer says what happens to them. L5
commits what is `fixed`, and L7 verifies it.

**The report asks one question**, an entry under **Your call**. It takes the place of every other entry about the
chain's findings, and of a **Step back** on the same concept:

- **Title**: what keeps going wrong.
- **Sentences**: what the PR wants that the fixes keep missing, and which round's fix brought which fault. Some faults
  are too strict and others too loose → name the line in the PR or the profile that makes both block.
- **Options**: **a** do less: the fixes that come out, and the promise of the PR that shrinks, before and after ·
  **b** another design, when there is one that no decider rejected · **c** carry on. Say which you would take, with "not
  tried" when nobody has.

Until the answer comes, the found log holds this question, marked `asked`, with the reason that only the user can
promise less. So a later run asks it again instead of fixing on.

**The answer** takes every `chain` mark off, so the count starts again. Log it as a **Step back** answer (SKILL.md **The
PR's logs**), and go on from L2 with the rounds that [loop-report.md](./loop-report.md) gives item 1:

- **Do less** → the fixes come out, **own hunks only**, and the PR's text gets the smaller promise, as an
  `author-step`. A finding that only breaks the old promise is `ruled-fine`. The others are `open`.
- **Another design** → as a **Step back** redesign the user picked (loop.md L1).
- **Carry on** → ask a decider, as above.
