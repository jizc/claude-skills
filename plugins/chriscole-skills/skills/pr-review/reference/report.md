# Step 7d: write the report

**The report answers two questions: can this merge, and what should I do now?** It is one message with one numbered list, grouped by what you recommend and numbered in the order to act. The evidence goes in a **details file**, and each thing is said once.

##### Write it so a tired person understands it

The author is reading this at the end of their day, on a phone, on a change they wrote three days ago. Write for them.

**Say what happens before you say why.** Every finding has an effect a person can picture and a mechanism only the code explains. The effect comes first, in its own sentence, and it is the sentence someone who has never opened this repo can still act on.

| Don't | Do |
|---|---|
| "The broadcast reads a snapshot taken before the mutation." | "A second author keeps seeing the old order until they reload." |
| "`reorderMomentsChain` is non-atomic." | "The drag sticks about half the time. The other half it springs back." |
| "Null dereference on the deleted-entity path." | "Open a moment someone else just deleted and the editor goes blank." |
| "The lookup is not locale-aware." | "An en-GB project shows American spelling." |

**Rules that make that happen:**

- **One idea per sentence. Twenty words at most.** Active voice, present tense. Split a sentence that carries two ideas, and keep the words that make it correct.
- **Name a person and what they are doing.** "An author dragging a moment", "a learner halfway through a module", "whoever deploys this next". Not "the caller", "the consumer", "the client".
- **Use the repo's nouns and no others.** The repo's glossary is the vocabulary — `CONTEXT.md`, `GLOSSARY.md`, or whatever the profile names. Define anything it omits in one clause, the first time. If you invented the word, it was probably not worth saying.
- **Keep code-internal words out of the effect sentence.** Payload, snapshot, invariant, idempotent, propagate, hydrate, dereference, non-atomic, race — these describe the machine, not the person. They belong in the mechanism sentence, once, or nowhere.
- **Prefer the concrete.** "Loses the order" over "fails to persist state". "Twice in a row" over "under concurrent invocation". "Half the time" over "intermittently".
- **No hedging.** "May potentially fail under certain conditions" says nothing. Say when it fails, or find out.

**The test before you post:** read the effect sentence to somebody who has never seen this code. If they cannot tell you whether it matters, it is still written for the compiler. Rewrite it.

**Write the details file first**, then print the report from it.

## The report

Everything the user reads, in this shape:

```
🛑 ***Orders made offline are sent once the shop is back online***

## 🤔 Your call

1. **An order from two tabs can be stored twice.** Both tabs send it when the buyer comes back online. Nothing in the repo says which one should win.
   ↳ **1a** keep the first · **1b** keep the last · *I'd take 1a:* online orders work that way.

## 🛠️ Fix now

2. **Nothing tests that a resent order is checked against the main database.** If a later edit breaks this, a buyer can pay twice. This one blocks the merge.
   ↳ *Fix:* two more cases in the test that already checks this for `UpdateOrder`.

3. **The PR's description doesn't warn about the first sync after the update.** A shop with a long queue can look frozen for a minute.
   ↳ *Fix:* one line under the description's risks.

## 💡 Fix too, if you want

4. **A stored order can be reported as failed.** If the database fails right after the write, the buyer sees "Order failed" and may order again.
   ↳ *Fix:* retry the confirmation. This is the biggest one: it changes how results are handled.

5. **Coupons are not checked again when the order is sent.** A buyer who comes back online after a week still gets last week's discount.
   ↳ *Ruled fine:* the terms promise the price from when the order was made. Say "overrule 5" to change it.

## 📌 Not caused by this PR

These bugs were there before, and the PR works without fixing them.

6. **Undoing a removal right away can lose the item.** The cart looks right, but the item is gone after a reload. [#73](https://github.com/example/shop/issues/73) is related, but doesn't cover this.

## 👉 Request changes, because of 2

CI is green on [`a1b2c3d`](https://github.com/example/shop/commit/a1b2c3d), and I changed nothing. 4 and 6 come from reading the code, not from a run. Details: `<scratch>/pr-12-report.md`

**1 needs your answer:** 1a or 1b?

**How should I fix 2 and 3?**

- **Fix once** (my pick): one round of fixes, each one proved and reviewed again, then a check of the whole PR. 2 only adds tests, so one round should do. 3 is one line in the PR's description.
- **Fix until green**: the same, repeated until nothing blocks, up to four rounds.

**Add any of these if you want them:**

- **all**: fix 4 too
- **issues**: make a GitHub issue for 6
- **push**: push the fixes when the checks pass, and bring the PR's description in line

For example: "1a, fix once, push".
```

**The title** is what the PR does, in the author's terms, short enough for one line. The icon in front of it says how the PR stands now, and each message with the title picks it afresh. The first one that fits:

- 🔧 this run is still working on it: deciding, fixing, proving or verifying, whatever the verdict is so far.
- 🛑 **Request changes**.
- ⏳ **Approve**, but it can't be merged yet: the fixes aren't pushed, or CI on the pushed commit is still running or isn't known.
- ✅ **Approve**, and it can be merged this minute.

The title is bold italic text and not a heading: a terminal would style the emoji along with a heading.

**Approve** when nothing Blocks, and no question about this PR's own code would Block if the answer went the wrong way. However long the other lists are, they don't hold it back.

**Where each ruling goes.** The other files name findings by their ruling. The report shows them in these groups, in this order, and leaves out an empty group:

| Ruling | Group |
|---|---|
| **Needs your decision**, a `stuck` finding, **Step back**, a chain's answer that failed (loop-chain.md), a fix that broke something (loop-report.md, item 2) | 🤔 **Your call** |
| **Change before merge** (it Blocks), an `author-step` | 🛠️ **Fix now**, before the others, ending with "This one blocks the merge." |
| **Noted**, and you recommend the fix | 🛠️ **Fix now** |
| **Noted**, any other; rewriting the PR's description (deliver.md **Closing**; its *Fix* says that it happens after the push) | 💡 **Fix too, if you want** |
| **Decided for you** | 💡 **Fix too, if you want**, with *Ruled fine* in place of *Fix* |
| **Worth its own PR** | 📌 **Not caused by this PR** |

**You recommend a Noted fix** when it is small and its fault is likely to be met, or when it only touches tests, comments, docs or the PR's text. One that takes a crash or a database error at the wrong moment goes under **Fix too**, however bad the outcome. Read the code a fix touches before you say how big it is.

**An entry** has three parts, in every group:

1. **The title**: what goes wrong, in plain language.
2. **One sentence** with what the title leaves out: who meets it and when, or what they are left with. A second one carries only what the reader needs in order to answer: "This one blocks the merge.", a related issue, or why a **Your call** is open. A **Step back** or overlap entry (below), or one for a chain's answer that failed (loop-chain.md), takes the sentences its facts need.
3. **One line starting with ↳**, on its own:
   - *Fix:* one sentence. A **Decided** choice with a real alternative is said in it: "reject it, as the import does, instead of a default". A second one carries only its `COST`, or what makes it big when it is more than a few lines.
   - *Ruled fine:* the reason in one sentence, then `Say "overrule 5" to change it.` The worst that still goes wrong gets a sentence between them when the entry hasn't said it.
   - the lettered options of a **Your call** entry, and which you would take and why, when the evidence leans one way. An item marked `not this PR's` says that a change goes in a PR of its own.

Everything else about it goes in the details file, where "explain 3" finds it: paths, causes, code examples, repros, other ways to reach the fault, and what was tried.

**The numbers run through all the groups**, so "fix 5" means one thing. A letter belongs to its number.

**Step back** lists each concept in the found log (SKILL.md **The PR's logs**) with findings from three runs or more, this run included, whatever their level, counting only runs after the one that holds its last answer: at most three, the ones with the most findings. A round of the loop that added a finding counts as a run. It also lists a cause in another system that this PR works around, once a finding or a decision rests on it: the *ask* is then whether to fix it there, once per PR. An unanswered **overlap** (SKILL.md step 1) goes first: the entry gives its link, author, state and opening date and what both PRs do, and the *ask* is whether to stop, trim this PR, or go on. The entry's sentences say what keeps going wrong, how many findings over how many runs. The *ask*, its options line, is the one redesign that would have made those findings impossible: **a** here, in this PR · **b** carry on as it is. A redesign, a smaller scope, a fix in the other system or carrying on is the user's choice, and the entry never moves the verdict. The user tends to follow an entry, so a concept earns one only when its *ask* passes both checks:
1. **It covers the findings.** Go through every line the log has under the concept, except those marked `stays`, and mark whether the redesign would have prevented it. Some are left over → the concept is too wide: split it, rename its lines in the log, and count each part again from the start. The entry's count is the lines it covers.
2. **It is new, and it works.** Look it up among the options that this run's decisions rejected (the discarded file). A rejected one comes back only with something the decision didn't know, and the entry says what. Then try it on a few ordinary cases that work today, with the build you have or a short script. One breaks → another redesign. Trying it takes building the redesign itself → the *ask* ends with "not tried".

No redesign passes → no entry, and a line in the discarded file instead: the concept, its runs, the redesign you weighed and the check it failed. So every concept that reaches the count ends up in the report or in that file. One that passes is listed also when you would carry on.

**The emojis are the ones shown**, one per heading, and the four icons above only on the title. The profile says no emoji → leave them out, and put "Working:", "Request changes:", "Approve, not yet ready:" or "Approve:" before the title.

**No tables in the report**: a terminal wraps them into rubble. No counts of what was dropped, no refuted claims, no account of the method.

## The ending

**The 👉 section is where the user starts reading**, so somebody who reads nothing else knows the verdict, what this run did, what it didn't check, and how to answer. It has, in this order:

1. **The verdict, in the heading**: "Request changes, because of 2", "Approve: the PR can merge as it is", or "Approve, once the fixes are pushed".
2. **One paragraph, at most five sentences**: CI or the machine checks, at which commit. What this run changed: fixes, commits, pushed or not and why, the PR's description, a comment; or "I changed nothing". Then whatever makes the verdict weaker than it sounds: a check that failed or didn't run, a check that ran before the last change, an outcome nobody traced, a finding without a skeptic, a counterpart nobody read. The other files call this **Not checked**. Last, the path of the details file.
3. **After fix rounds**, one line before that path: `<n>` fixed in `<k>` rounds, `<b>` of them faults from the loop's own fixes (leave out a 0), `+<a> −<d>` lines. A fix without a test that should have one, or one that rewrote an author's line, is named here with a few words.
4. **The questions**: the **Your call** numbers that need an answer, then how to fix what is under **Fix now**, then what can be added. deliver.md says which ways and additions apply. Leave out what doesn't, and give the example only when there is more than one thing to answer.

Nothing to answer → the user's next step in one sentence, like marking the PR ready. Work still running → what it is, and that nothing is needed from the user.

**Later messages in the same run** don't repeat the report:

- **After an answer**, a fix round included → what it asked for and how that went, one sentence for each thing, with links to issues it made. Before it, the title and the groups again with only what is open now. An entry keeps its number and takes one line, clear on its own. A new one takes the next free number, and is written whole. The answer can also close an entry it doesn't mention (**Reading the answer**).
- **No answer since the last message**, like the end of CI → the title with its icon as it is now, and no groups. One sentence says that the questions above still stand, or, with none open, what the user's next step is.

## Reading the answer

Numbers, letters, "fix 5", "issue 6", "branch 6", "fold 6", "overrule 5" and plain words all count.

- **"Fix once" or "fix until green"** covers everything under **Fix now**, an edit to the PR's text included, and the numbers named with it. Merging the base is the one exception: it takes **merge base** or its number.
- **"All"** adds the numbers its line gives: every *Fix* under **Fix too**. A *Ruled fine* one is changed only by its number.
- **A bare yes** takes the fix choice you marked as your pick, and no additions.
- **"Explain 3"** → print that entry of the details file, whole, and ask again. It closes nothing.
- **Can't tell which they mean** → ask.
- **An answer that comes while a round runs** gets the round after it (loop.md L6).

What the answer closes:

- **Turned down, by number or by a plain no** → noted in the ledger, and later reports and questions in this run leave it out. For a **Step back** entry it means carry on.
- **Shown in the message they answer, and not mentioned** → the same, except a **Your call** entry. Nothing is done about it: no fix, no issue, no push. Its line in the noted log keeps later runs from listing it again. Only **push** is offered again, as long as commits that passed verify are not pushed and nothing is marked `brought`.
- **A Your call entry**, and a fix that broke something (loop-report.md, item 2), close only on an answer that names them. A plain no, a bare yes and silence leave them open, except that a plain no closes a **Step back** entry.

## The details file

`<scratch>/pr-<n>-report.md`, for "explain 3", for a comment on the PR, and for whoever wants the evidence:

```
# <the title>

`<fixed-point>` → `HEAD` · **<N>** commits · **<F>** files
build **passed** · tests **passed** · tripwires **clear** · live check **passed** (<mode>) · counterpart **read** (<name>@<version>) · worst outcomes **<t> of <n> traced** · verify **passed** at <sha> (V1 V2 V3)

## <number>. <title>

`path:line` · <blocks: the Severity clause it meets | noted> · <new here | there before this PR>

- **What happens**: <the full account: who meets it, every way to reach it, what they are left with>
- **Why**: <the mechanism, one sentence: this is where the code words go>
- **Repro**: <the finding's `REPRO`, copied>
- **Fix**: <one sentence>
- **Decided**: <the choice made> · *basis:* <the evidence> · *instead of* <the rejected option> · *still goes wrong:* <COST>
- **PR says**: "<the declaring sentence>": <why it still stands>

Discarded reasoning: `<path>` · noted by earlier runs: <n>, in `<the noted log's path>` · turned down in this run: <n>
```

- **An entry for every number in the report.** `Decided` only when step 6c chose; `PR says` only when the PR declared the behaviour. A **Your call** entry adds why it was escalated. A **Step back** entry adds its runs, its count and two or three of the titles.
- **The facts row** is the second line, with only the checks that ran. Write `tests **not run**` or `tripwires **not checked**` rather than leaving either out. `counterpart` appears only when step 4b had one: **read** when the verdicts that turn on it cite its source, **not read** when any of them rest on a mock or mirror. `worst outcomes` appears only when the backwards finder ran; outcomes the PR's own words leave open are counted apart: `**4 of 5 traced**, 1 left open by the PR`. A live check that tried findings adds how many it reproduced. `verify` appears only when code was fixed: **passed** at the SHA it ran on, or **failed** with what broke. An Approve that follows a fix without it is not an Approve, unless the fix only changed comments or docs. Anything here that failed, didn't run, wasn't read or wasn't traced is said in the ending too.
- **The count of noted ones** is the entries step 3 read that are still in the log. Leave out a count that is 0.

An entry clears the same bar as any finding, in the report and here: name what breaks, and who meets it.
