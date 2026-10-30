---
name: code-comments
description: Use when writing, editing, or reviewing a code comment in any codebase -- calibrating a comment's voice and verbosity, deciding whether a comment earns its place, judging whether to comment at all, or writing an API documentation block (kernel-doc, rustdoc, a docstring). Linux kernel trees take references/kernel.md on top of it; reviewing comments that already exist takes references/reviewing.md. Pair it with cel-prose:prose-voice, which carries the voice rules this skill depends on. For a commit message use the cel-prose:commit-message skill; for a doc-focused kernel patch review use kdoc.
---

# Code comments: voice and verbosity

**Load cel-prose:prose-voice now, as your next tool call, before any
other step in this skill.** It carries rules this file does not: the
grep that decides whether a term is coined, the causal-link count per
sentence, and the words-to-drop list. The sections below cite a few of
its rules in passing; they are pointers, not a copy. Where the two
disagree, this skill's more specific rule wins.

## Core principle

The first tool for making code understandable is the code, not
the comment. Write the function so its working is obvious -- by
naming, structure, decomposition, named constants -- and most
comments become unnecessary before you type them. Kernel
coding-style is emphatic: "it's much better to write the code so
that the working is obvious." A comment is the fallback for what
the code cannot be made to carry, not the first move.

For the residue that naming and structure cannot express -- an
intent, a rationale, an invariant the code depends on, a hazard --
say the non-obvious thing and stop. A comment that restates the
code has a cost: it adds maintenance and goes stale the first time
the code changes underneath it.

## Start at zero

The starting state is **no comments**. Not "comment as you go, then
prune" -- commenting as you go produces narration, and pruning your own
narration is the check that never happens. Work in this order:

1. **Write the code complete and bare.** No comments at all, not even
   placeholders. Name things precisely while you do it.
2. **Reread it as someone who has never seen it.** Note where you
   actually stumble: a constant with no story, an ordering that looks
   arbitrary, a branch whose reason is offstage.
3. **Fix what the code can fix.** Each stumble gets the code-first
   treatment below before it gets a comment.
4. **Add comments only for what survives**, each drafted at one line
   (see "Length budget") -- the always-comment floor, plus the facts
   step 2 surfaced that step 3 could not absorb. The reason a branch
   exists is a surviving fact; the story of how it
   came to exist is not (see "History is not a comment's subject"
   below).

Every comment is now an addition you chose and can name a reason for.
If you cannot say which floor item or which surviving fact about the
code as it stands a comment covers, it does not go in.

Entering mid-stream: when the code is already drafted and already
carries comments, delete the ones you wrote and rejoin at step 2.
Comments that were in the file before you touched it are the reader's
context, not yours to defend -- judging those is review, and
[references/reviewing.md](references/reviewing.md) governs it.

## Code first: eliminate before you explain

Most first-draft comments are a signal that the code has not yet said
what it means. The moves, cheapest first:

- **A precise name.** A function or variable whose name states
  intent removes the summarizing comment. `if
  (!fh_within_export(fh, exp))` needs no comment; the extracted
  predicate says what a `/* reject handles outside the export */`
  would have.
- **A named constant or enum** removes the "what does this literal
  mean" comment: the name carries it, in every use site.
- **An extracted helper** removes the "this block does X" banner:
  the call reads as the sentence the banner would have written.
- **Structured control flow** (guard clauses, early returns)
  removes the "handle the error case" narration.
- **An assertion** documents a precondition *executably*:
  `lockdep_assert_held(&serv->sv_lock)` states and enforces what
  `/* caller must hold sv_lock */` only claims -- and unlike the
  comment it cannot silently go stale.

Elimination beats a terse comment, and a terse comment beats a
verbose one.

## The gate: could the reader have written it?

One question, applied to every comment before it goes in:

> **Could a reader who has never seen this code write this comment
> from the adjacent lines alone?**

If yes, it adds nothing. Delete it. (Ousterhout's redundancy test;
see [references/literature.md](references/literature.md).)

This is deliberately a test on the text in front of you, not on an
imagined future reader's loss -- that one is easy to answer generously
in your own favor, so it is kept for review time, where the comment
already exists and the burden runs the other way.

"The adjacent lines" is narrower than what the reader has. Two
widenings, both of which sink a comment that passes the bare gate:

- **The rest of the codebase.** The struct definition, the header
  declaration, the caller, the callee, a comment already sitting
  elsewhere in the file. Grep before adding. When a fact is recorded
  elsewhere and the reader might not find it, point at that place
  rather than copying what it says.
- **Your own diff.** One rationale governing several sites is one
  comment, at the site where a reader first meets the condition. The
  later sites go bare.

A comment can pass the gate because the code cannot show its subject
and still not belong, because its subject is the patch rather than
the code:

- **History is not a comment's subject.** In a comment you are
  adding, what the code used to do, the incident that exposed the
  bug, and why this patch changed it belong in the commit message,
  where `git blame` and `git log` find them. A comment describes the
  code in front of the reader as it stands. The test: rewrite the
  comment in the present tense, as a fact about the code in front of
  the reader, then strike every clause that is only true of the
  patch, the bug, or the prior code. Narrative can wear the present
  tense, so the discriminator is the object of the why. A comment's
  why is the constraint a later editor must keep ("Hold the lock
  across the check; the entry can otherwise be freed underneath
  it"). A commit message's why is how that constraint was found: the
  failure sequence, the symptom, the reporter, the prior shape of the
  code. A rejected alternative a later editor would be tempted to
  reintroduce is a present hazard, not history: state the alternative
  and why it is refused, without the story of when it was tried. What
  survives is the comment; what you struck is material for the commit
  message, written to the cel-prose:commit-message skill's form
  rather than pasted in. When nothing survives, there is no comment.
  This rule governs comments the patch adds; a history comment
  already in the tree is judged by the deletion test in
  [references/reviewing.md](references/reviewing.md), not struck for
  its tense.

## Length budget

Adjectives like "terse" do not constrain; numbers do. Unless the
comment is an API documentation block, which is sized by its contract:

| Length | When |
|---|---|
| **One line** | The default, and the great majority. |
| **Two to four lines** | Only for a floor item that needs the room -- a barrier pairing, a caller obligation invisible at the site, a non-obvious workaround's why. The floor list governs, not these three examples. |
| **Longer** | Must name what cannot compress -- an ordering argument, a barrier-pairing diagram, a protocol state table, a hardware erratum, an algorithm derivation, a data structure's layout and its locking rules. Content no reformatting of the code could convey. |

If a paragraph could be three lines, make it three lines. If three lines
could be one, make it one. A block comment that could be one line is
the most common form of earned-nothing length.

There is no target comment *ratio* -- that is folklore, and no credible
study supports it. The budget is per comment, not per file. Draft
every comment at one line. Add a second line only once you can name
the floor item that needs it; add a fifth only once you can name what
cannot compress. A first draft that lands at three lines and gets cut
to one on request has cost a round trip the budget exists to prevent.

## Banned openings

A comment whose first words announce that it is about to restate the
line below. Presume noise; do not write one. If the fact is real,
rewrite so the comment *leads with the why*, then re-run the gate.

`Now ...` · `This function ...` · `This method ...` · `Loop over ...` ·
`Iterate ...` · `Check if ...` · `Check whether ...` · `Set the ...` ·
`Get the ...` · `Increment ...` · `Decrement ...` · `Initialize the
...` · `Allocate ...` · `Free the ...` · `Handle the ... case` ·
`Helper to ...` · `Call ... to ...` · `Make sure ...` · `We ...` ·
any banner captioning a block, any `--- section ---` divider

```c
/* Now enable the transmitter */          /* banned: "Now" */
/* Check if the handle is stale */        /* banned: "Check if" */
/* Helper to free the reply buffer */     /* banned: "Helper to" */
```

Two exceptions, both on content rather than phrasing. The list does
not reach inside an API documentation block -- a kernel-doc summary
line opens `Allocate a struct svc_rqst` by convention, and `Return:`
and `Returns ...` are its grammar. And a caller obligation or hazard
is not narration: "Make sure the caller has dropped the lock before
this returns" states something the code cannot, so the banned string
at its front does not sink it. Neither exception says imperatives are
fine -- almost every entry on the list is an imperative already. Judge
on the gate.

## The always-comment floor

Over-commenting is a *named danger* in kernel coding-style. But
under-commenting new code is equally disfavored ("comments are most
notable by their absence"). The floor names what must not go
unrecorded:

- Every memory barrier or explicit ordering primitive -- one line
  on *why* it is necessary and, where it pairs, what it pairs
  with.
- The locking rules for a shared data structure -- somewhere
  central.
- Major data structures -- comprehensively.
- Any non-obvious "cleanup" or workaround -- *why* it is done that
  way.
- Non-obvious constraints and caller obligations.
- A known shortcoming -- a FIXME/TODO naming the hazard.

This is a floor, not a quota. It licenses nothing beyond itself, and a
comment outside this list still has to pass the gate.

## Voice

- **Why and what, never how.** Kernel coding-style is explicit:
  "NEVER try to explain HOW your code works." State the purpose or
  the rationale; let the code show the mechanism. The prohibition
  targets mechanism the code already shows -- a non-local ordering
  or barrier-pairing argument the code *cannot* show locally is
  why, not how, and earns its space.
- **Imperative mood, no pronouns.** "Drop the reply" not "we drop
  the reply." "Inform secondary MMUs" not "this tells the other
  MMUs." (maintainer-kvm-x86)
- **Describe mechanism and causation**, in order: what happens, in
  what order, why. This mirrors the cel-prose:prose-voice rule for
  all kernel prose.
- **Sentence case, ASCII, single blank between sentences.**
- **Wrap comment text** to the width the surrounding file uses,
  and refill it with `fmt`. The kernel's is 80 columns minus the
  comment's indentation and the ` * ` prefix (`fmt -g 77 -w 77` at
  column 0; see references/kernel.md for the formula).
- **Tail comments follow the project.** The kernel forbids them;
  other codebases use them idiomatically for short notes. Anything
  longer than a few words reads better as a freestanding comment
  above the code in any language.
- **Register:** old high-trust code sometimes reads informally
  ("belt and suspenders", "I'm not sure but"). That tone is earned
  in place; for new code write the plainer imperative form.
- **In a file that implements a specification, do not borrow its
  keywords.** In a file that quotes or implements a normative
  specification -- an RFC, but equally a PCIe, IEEE, or POSIX text
  -- an obligation phrased with "must", "should", or "may" reads
  as a paraphrase of the spec's requirement levels, and a reader
  goes looking for the clause it paraphrases. The scope is the
  file, not the paragraph. The collision is with obligation and
  permission, not possibility: "the list may be empty" states what
  can happen and stays; "required" and "optional" are ordinary
  English and stay. Reserve the deontic use -- "the caller must",
  "callers should", "a server may" -- for statements that restate
  an actual requirement in the cited spec. For a local obligation,
  prefer the assertion (see "Code first"); where a comment is
  still the right home, state the condition or the consequence
  instead: "the completion handler frees the reply buffer" rather
  than "the caller must not free the reply buffer", "does not
  sleep" rather than "must not sleep". For a local permission,
  write "can" or state the fact: "a stale handle is rejected here"
  rather than "the server may reject a stale handle here". Where
  the requirement really is the spec's, name the section, and
  capitalize the keyword when you use one -- the one exception to
  sentence case above -- paraphrasing the clause rather than
  pasting it: "RFC 8881 Section 8.4.2 requires a new client ID
  after NFS4ERR_STALE_CLIENTID" or "the client MUST establish a
  new client ID (RFC 8881 Section 8.4.2)". A kernel-doc
  `Context:` line is exempt: "Expects @lock to be held by caller"
  and "May sleep" are that section's fixed grammar. The worked
  examples in this file and in references/examples.md are mm/
  code, where this rule is off; that is why they use "must"
  freely.

## The API-documentation exception

The gate does *not* govern an API documentation block -- kernel-doc
(`/** */`), rustdoc (`///`), a docstring. These state a contract for a
caller who cannot see the body, so **completeness governs**: what the
function does, every parameter, what it returns, and the conditions the
caller must satisfy (execution context, locks held or taken, sleeping
behavior).

**Never drop a parameter to save words.** kernel-doc requires every
parameter, in order; a missing one is a `make W=1` warning, and rustdoc
and docstring conventions expect the same completeness. The length
budget above does not apply here and neither does the redundancy gate.

Completeness is measured against the contract, not the body. A
kernel-doc block states what a caller can rely on and what a caller
must provide. It does not state how the body achieves it or which
functions call it today -- those are implementation and change without
notice, and a caller who reads them into the contract is misled when
they do. The exception is a callback or ops-table method: the layer
that invokes it and the condition under which it is invoked are its
interface and belong in the block. A list of the ordinary functions
that currently happen to call it is not. The "never how" rule under
Voice applies inside the block; the "mechanism and causation, in
order" bullet there orders the sentences of a contract, not the steps
of the body.

Test each sentence: does it tell a caller something to rely on,
something to provide, or something to avoid, without reading the body?
If not, it is not contract: cut it. If what you cut was a why the body
cannot show, it is an ordinary comment at the site in the body and
goes through the gate like any other. A sentence that fails the test
may still be carrying a contract in disguise; restate that instead:

```c
 * Walks the hash chain under rcu_read_lock() and takes a   /* how */
 * reference on the match before dropping it.
```
```c
 * Takes a reference on the returned entry; the caller      /* contract */
 * releases it with nfsd_file_put().
 * Context: does not sleep.
```

Locking is contract. A lock passed as a parameter carries its ownership
on its `@param` line; everything else about locking lives in
`Context:`, in one line: the locks the caller must hold, and the locks
the function takes and releases on its own. Whether the caller may also
hold one of those follows from the lock type; say so only when it is
true. Narrating the acquire and release sequence through the
description paragraph is how, not contract.

Over-commenting applies to the *content* of each line, not to which
lines exist. Every parameter gets a line; make the line say what the
signature cannot -- units, ownership, lifetime, nullability, valid
range, what a flag actually selects:

```c
 * @lock: the lock                      /* nothing the signature lacks */
 * @timeo: timeout                      /* in what unit? 0 meaning? */
```
```c
 * @lock: acquired on entry, released before return
 * @timeo: timeout in jiffies; 0 waits forever
```

The kernel's grammar for this block, which symbols require one, and
the subsystems that forbid it on internal functions are in
[references/kernel.md](references/kernel.md).

## Worked calibration: before and after

**Restating the code -> delete it.**
```c
/* Now enable the transmitter */          // NO: mirrors the call
ew32(TCTL, tctl | E1000_TCTL_EN);
```
A reader could write that comment from the line below. Cut it.

**Narration -> the why the code cannot show.**
```c
time = jiffies;   /* set the start time for the receive */   // NO
```
```c
/* Snapshot before the DMA so a stall shows up as elapsed time. */
time = jiffies;                                              // YES
```
The rewrite keeps only the fact the code cannot show -- what the
timestamp is *for*.

**A bare barrier -> barrier plus reason.**
```c
smp_wmb();                                          // NO: silent
```
```c
/* Publish the initialized node before the store that makes it
 * reachable; pairs with the load-acquire in the reader. */
smp_wmb();                                                  // YES
```
4.Coding.rst requires the why-line; naming the pairing site is the
kernel norm.

**An invariant a reader cannot see locally -> state it.**
```c
tlb_ubc->writable = true;                           // NO: silent
```
```c
/* If the PTE was dirty, assume writable. The caller must
 * try_to_unmap_flush() before the page is queued for IO. */
tlb_ubc->writable = true;                                   // YES
```
The caller obligation is invisible at this line and critical for
correctness -- exactly what a comment is for.

**One fact at several sites -> state it once.**
```c
/* An admin revoke stays on cl_revoked: NFS4ERR_ADMIN_REVOKED is
 * how the client learns of it. */
if (badhandle && !(sc_status & SC_STATUS_ADMIN_REVOKED))
	...
/* An administratively revoked @dp is left where it is: the
 * client has NFS4ERR_ADMIN_REVOKED still to collect. */  // NO
if (sc_status & SC_STATUS_ADMIN_REVOKED)
```
```c
/* An admin revoke stays on cl_revoked: NFS4ERR_ADMIN_REVOKED is
 * how the client learns of it. */
if (badhandle && !(sc_status & SC_STATUS_ADMIN_REVOKED))
	...
if (sc_status & SC_STATUS_ADMIN_REVOKED)                 // YES
```
Read alone, each block passes the gate: the fact is real and the code
cannot carry it. Read together they are one fact written twice. State
it where a reader first meets the condition and leave the later sites
bare.

## Quick reference

| Situation | Do |
|---|---|
| Comment restates the line below | Delete it |
| Comment opens with a banned string | Delete it, or rewrite to lead with the why |
| Fact already in the header, caller, or callee | Don't restate it; point at it if it is hard to find |
| A name/const/helper would remove the need | Refactor, don't comment |
| Memory barrier or ordering primitive | One line: why, and what it pairs with |
| Locking rule | State centrally; prefer an executable assertion in code |
| Non-obvious workaround / cleanup | Comment *why*, cite erratum/RFC if any |
| Obligation in a file that implements a spec | State the condition, not "must"; capitals and a section number only for the spec's own requirement |
| Known shortcoming | FIXME/TODO naming the hazard |
| Public / exported function | Full API doc block: every param, return, `Context:`, caller obligations; contract only, no body mechanism, no list of current callers |
| Explaining *how* the code works | Rewrite the code instead |
| Why the code changed, what it did before | Commit message; keep only the constraint it protects |
| One rationale governs several sites | State it once; leave the rest bare |
| Placing a comment at end of line | Follow the project; the kernel forbids it |
| Judging a comment that already exists | [references/reviewing.md](references/reviewing.md) |

## Before you finish: the comment list

Per-comment checks structurally cannot catch duplication and volume,
because each instance passes on its own. So do this last, once:

**Extract every comment you added into a flat list, stripped of the
code around it, and read the list.** Out of context, narration and
repetition are obvious; in place, they are invisible.

Against that list:

- **Any two entries saying the same thing collapse to one.** Keep it
  where a reader first meets the condition. An API documentation block
  you added extends this outward: check the file for an existing block
  stating the same contract, added or not.
- **Any entry that reads as a caption** -- a sentence that only makes
  sense next to the line it sits on -- is narration. Delete it, or
  refactor the code it was propping up.
- **Every remaining entry names its reason:** a floor item, or a fact
  the code cannot carry (intent, invariant, hazard, caller
  obligation). If you cannot name it, cut it.
- **In a file that implements a specification, any entry using
  "must", "should", or "may" as an obligation** either restates a
  requirement in that spec -- cite the section -- or gets restated
  as a condition or a consequence.
- **Any entry in the past tense, or that names this patch, a bug, a
  reporter, or a previous behavior, is commit-message material.**
  Move it; keep only the present-tense constraint it was protecting,
  if one survives.
- **Every entry that is not an API documentation block and runs over
  one line names the floor item that bought the room, or, past four
  lines, the thing that cannot compress.** Give each entry its line
  count and, beside it, that justification; a slot left blank is the
  finding, and the entry shrinks to one line. "It explains the change
  well" is not a floor item.

Then, in place: every comment near code you **changed** must still be
true. A stale comment is worse than none; update it or drop it. Still
true is not the test when the patch changed what a function *is*: a
function that left or joined the API surface -- `static` added or
removed, `pub` dropped, a leading underscore, an `EXPORT_SYMBOL` --
has its documentation block re-decided, not merely re-checked. Keep
only what the code cannot show and no other block already carries;
what survives is an ordinary comment and goes through the gate. If
nothing survives, drop the block. The block may not be in the diff:
kernel-doc often sits on a header prototype. Go find it. And every
comment you edited, whether you added it or it predates the patch,
is refilled to the file's width before you stop: no line short of it
when the next word would fit, none over it. Cutting words from a
wrapped block leaves short lines that read as a second edit waiting
to happen. An edit that keeps every line's length does not reflow the
lines around it. For a kernel tree,
[references/kernel.md](references/kernel.md) gives the command and
the procedure; do not hand wrap prose there.

## Going deeper

- [references/reviewing.md](references/reviewing.md) -- judging comments that
  already exist: the four verdicts, the deletion test, review output
  format.
- [references/kernel.md](references/kernel.md) -- the Linux kernel
  overlay: kernel-doc grammar and which symbols require it, the
  wrap width formula, the tail-comment prohibition, and the sources
  behind the always-comment floor.
- [references/documentation.md](references/documentation.md) --
  the official kernel guidance, quoted: coding-style S8, kernel-doc
  grammar, 4.Coding's always-comment floor, maintainer-tip and
  -kvm-x86, checkpatch mechanics.
- [references/examples.md](references/examples.md) -- annotated
  specimens across mm/, sched/, locking/, net/, lib/, arch/x86,
  in five categories, with the e1000 driver as a counter-example
  control.
- [references/samples.md](references/samples.md) -- comments the
  author added in a year of NFS and SUNRPC patches: about 140
  comment blocks, of which around 20 explain a why. That count is
  the calibration for how rarely an explanatory comment is
  warranted; the why comments are quoted nearly whole.
- [references/literature.md](references/literature.md) -- the
  empirical and practitioner evidence (Ousterhout, McConnell,
  Kernighan & Plauger, Martin; Padioleau, Tan, Fluri, Wen, Potdar
  & Shihab, Buse & Weimer) behind each rule, with weak claims
  flagged.

This skill is the home for code-comment guidance in any language or
project; the "Code comments" section in the kernel tree's CLAUDE.md
points here. It builds on the voice rules the cel-prose:prose-voice
skill owns, so load that skill first. When they disagree, the more
specific instruction wins; they are not meant to.
