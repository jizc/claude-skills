# Taking a fix out

A fix that failed leaves the tree, so L5 never commits it and the next fixer starts from the defect:
`hold.sh drop <FILES and TEST>`. The fixer returned no files or test → nothing to take out, and no call:
given none, the script acts on the whole tree.

**Its files hold another finding's hunks, and a round follows** → revert nothing. Those files stay out of
this round's commit, and **Last attempt failed because** says the old edit is still there, to be undone
before the new test is run, and the fixer's **Keep** line (L2) protects the good fix beside it. A fixed finding in those files stays `fixed`, and its commit is the round
that commits the file.

**Own hunks only** — when no round follows, or where a step says so. `git add -- <files>`, undo the finding's
change and take its test out by hand, save `git diff -R -- <files>` as its patch (`hold.sh in` puts it back),
and `git reset -q -- <files>`. A committed fix: undo it by hand, and commit that. Run the machine checks on
what is left, so the good fix beside it is committed now, unless the file still holds an `open` finding's
hunks. The changes can't be told apart, or the checks fail without them → take the whole group out, with
`hold.sh drop`, or `git revert <sha>` when it is committed. Its findings go back to `open`, or, when no round
follows, a `picked` one to `noted` or `adjacent`. A held one takes the state its decision gives.

**What came `from` a fix goes with it**: `dropped`, once the fix is out, by hand or by revert, unless it still
happens without that fix. Another of the loop's fixes can cause it too, and it is `from` that one then. One that
Blocks is `dropped` only after a skeptic has checked that.

## The machine is red, and no round follows

Find the group whose fix turns it red, in place of another round: take groups out with `hold.sh
out`, one at a time, and put each back with `hold.sh in` before the next. In a group that mixes `picked`
findings with others, take the `picked` hunks out first and rerun.

- **Green again with only `picked` hunks out** → those findings go back to `noted` or `adjacent`, with the
  broken test as the reason. The failure is `dropped`: it left with them.
- **Otherwise** → the whole group stays out. Its findings go back to `open`, or a `picked` one to `noted` or `adjacent`,
  with the broken test as the reason. The failure is `dropped` here too.

Then rerun the machine checks on the tree that remains, and record that run.
