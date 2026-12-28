# The author's lines: covered or held

A line from a commit in `<PR base>..<start>` is the **author's**: a decision the PR made. `<PR base>` is as
SKILL.md step 1 defines it, in every round. A `^` line predates the PR; one after `<start>` is the loop's
own. A fix that removes or rewrites an author's line is **held**, unless the line is **covered**.

**Three checks find them**, and any one is enough: the fixer's `REVERSES` (L2), `authors-lines.sh`
on the uncommitted fixes (L3), and a skeptic or finder in L3 or L4 naming a decision the fix undoes.

**Covered** — only these four:

- the finding's own `Where` line, when what the finding says is wrong is that line's text: a false
  sentence, a wrong value;
- a line the finding's **Decided** line names, or, for a **Step back** redesign, any line of the code it replaces;
- a carrier edit: the author's line survives word for word, with a trailing comma for an added
  argument, or moved unchanged into a variable;
- a test line changed only to add a case, or to strengthen the test the finding calls weak: every input and
  assertion it had still holds.

A line the decision only seems to imply is a new choice, so it is held. Covered lines still go into the L3
skeptic's prompt, each marked with what covers it. A rewrite already ruled covered, or decided to stand, is
not raised again.

**Only a comment is reworded**, and the line isn't covered → the fix stays in the tree, and its question goes to L2b at once,
before L3's skeptics start, with "keep the author's comment" and the new wording as the options. The new wording stands →
quote the old line in the **Decided** line, which covers it. Anything else, an escalation included → put the author's
comment back word for word. That settles it: the finding stays `fixed`, nothing is
left to ask, and L3 goes on with the machine, on the tree as it is now.

**Held**, for any other line — waiting for a decision. A fix not committed yet leaves the tree: `hold.sh out
<scratch>/<id>.held.patch <FILES and TEST>`. When its files hold another finding's hunks, only its own go
into that patch (**own hunks only**, [loop-take-out.md](./loop-take-out.md)); when they can't be told apart, hold the whole group. A fix L4
holds stays in until the answer. A held fix goes to L2b with "keep the author's line" as one option and the
fix as the other. Go by what the `DECISION` keeps, not by `CHANGE` alone:

- **the fix stands** → the lines the decision names are now covered, and quoted in the **Decided** line so
  they stay so. A fix still in the tree is `fixed`. One held out of it goes back with `hold.sh in` next
  round, and through L3 again.
- **the author's line stays** → the fix stays out. One still in the tree comes out now, **own hunks only**; a
  committed one, in a commit of its own. `CHANGE: needed` → `open`, with "keep the author's line" in its
  **Decided** line. `CHANGE: none` → `ruled-fine`. Other findings held with it go back to `open`, with no
  attempt counted.
- **escalated** → the author's line stays, as above, until the user answers.
