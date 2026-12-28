# A chain of fixes

Findings that keep coming from the loop's own fixes. loop-round.md L4 says what counts as one.

When a round follows, the chain
goes to L2b before any fixer gets it, as one question, with every **Decided** line in the chain and these options: a
different shape, a narrower one, one simpler rule that replaces the chain's fixes and decisions, keeping the fault
when it is only Noted, or taking every fix in the chain out.

- **A simpler rule** → the new finding stays `open`. Its **Decided** line names the fixes the rule takes out, and any
  of their tests that assert a replaced decision. The fixer changes those tests, and each still runs its finding's
  Repro. The earlier findings stay `fixed`: their tests show that the rule stops them too. In the report and in V2's
  list, the rule's commit, change and **Decided** line replace theirs.
- **The fixes come out**, **own hunks only** ([loop-take-out.md](./loop-take-out.md)) → each finding that isn't `from` a fix is `stuck`, and takes over the Repros
  of those `from` its fix, and why each fix failed. Those are `dropped`.
