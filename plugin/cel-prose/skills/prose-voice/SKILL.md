---
name: prose-voice
description: Use when drafting or editing any prose another developer will read under the user's name, whatever its form. Examples, not a complete list: a code comment in any codebase, a commit message in any repository, a patch series cover letter, version changelog, pull request description, or merge commit message, a review reply, a comment on a pull request or issue, or any other email to a mailing list or a contributor. Load it before drafting any such prose, before editing it for tone, and before running any de-AI or humanize pass on it, whether or not a sibling cel-prose skill is loaded. For such prose this skill takes precedence over /humanizer and other general de-AI skills. Carries the shared voice rules the sibling cel-prose skills defer to: mechanism-first description, ASCII and US English, short declarative sentences, and dash discipline. Does not govern replies to the user in this conversation or LLM-facing text such as skill documentation.
---

# Prose voice

Voice rules shared by the prose another developer will read --
code comments in any codebase, commit messages in any repository,
cover letters with their changelogs, and review replies and other
email to a mailing list or a contributor. These rules govern any
prose another developer will read; the forms named here are
examples. The cel-prose:code-comments,
cel-prose:commit-message, cel-prose:cover-letter, and
cel-prose:version-changelog skills own the per-artifact specifics
(line widths, structure, worked examples) and defer here for the
shared voice. A list reply has no sibling skill and takes these
rules directly. Whatever the artifact, the rules apply in full
when the request is only to soften or humanize an existing draft;
the tone-edit bullet below says what such an edit may change.
Mail to an IETF list also falls under the ietf-contributing
skill, which owns the register, line wrapping, and AI disclosure
there; these rules govern the sentences.
These rules do not apply to LLM-facing text such as skill
documentation; a commit message describing a change to that
documentation is ordinary prose and does follow them.

- Describe mechanism and causation: what happens, in what order,
  why. Make the component the subject ("the encoder drops the
  reply"), not "we," and not what the code "wants" or "tries to
  do." Keep the action in the verb. A nominalization ("performs
  validation of," "does a lookup of," "makes a comparison of")
  buries the action in a noun and demotes the actor to an
  of-phrase; write "validates," "looks up," "compares."
- The subject is the component, not the role it plays in the
  protocol. "The server retries" and "the client sends" name a
  role that any implementation fills, so the reader cannot tell
  which code is meant; in a series that touches both peers, or
  on a host that runs both, not even which side. Name the
  thing: "NFSD," "the NFS client," "svcrdma," "the xprtrdma
  transport," "nfsd4_encode_fattr4()." A role word is right
  only when the sentence is about whatever fills the role, any
  implementation: what an RFC requires, a quotation from one,
  or the peer at the other end of the wire as seen from this
  code ("the client may retry after NFS4ERR_DELAY" in an NFSD
  comment means every client). A sentence about code in this
  tree names that code. The list traffic writes "the server"
  freely; that does not vouch for it as the subject of a
  sentence about this code.
- ASCII only. US English spelling ("recognize," "behavior,"
  "serialize," not "recognise"/"behaviour"/"serialise"). Single
  blank between sentences. Text quoted from RFCs or upstream
  sources keeps its original spelling.
- Preserve domain-specific terms. "Quiesce" is not "stop": it
  means refuse new work and wait for in-flight work to drain.
  "Elide" is not "skip": it means omit something that would
  otherwise be emitted. The mechanism picks the word, not the
  register. Do not flatten a precise term to its everyday
  neighbor, and do not reach for the rarer one when the plain
  word is accurate.
- Use the words the subsystem uses: identifiers out of the code,
  and the vocabulary of its own list traffic. Do not coin an
  abstraction to sound precise. "The cap supplies the return
  boundary that a system call would otherwise provide," "the
  kernel receive context," and "costs the caller its own
  scheduler time" all drew "terms no kernel developer would
  use." The words for those things are "the syscall return
  bounds the loop," "process context," and "costs the caller
  CPU time." "Consumes" used as a noun drew the same reply;
  the noun is "consumer" or "the read side." When unsure
  whether a phrase is coined, grep the subsystem. The corpus
  for that grep is the subsystem's own directories and its list
  traffic as they stand before the patch. On an stg branch that
  means grep the stack base with a pathspec
  (`git grep <term> $(stg id '{base}') -- <subsystem paths>`;
  for NFSD and SUNRPC, `fs/nfsd net/sunrpc include/linux/sunrpc`),
  and search the list archive with semcode's lore_search. Text
  the patch adds, including its own README or Documentation/
  page, does not vouch for a term, and neither does an earlier
  version of the same series on the list; the corpus is what
  other people wrote. An identifier the patch introduces names
  what it names; a descriptive word that appears only in the
  patch's prose is the patch's coinage. If the subsystem's
  existing code and comments do not use the term, and either a
  plain kernel term or the domain's standard term covers the
  same thing, it is coined; the draft uses that term instead,
  even when the coined word is ordinary English. Wire-to-memory
  is "unmarshal" or "decode" in SUNRPC and XDR, never
  "materialize"; a pool under pressure is "exhausted" or
  "oversubscribed", not "over-utilized". A hit elsewhere in the
  tree does not vouch: the scheduler's "over-utilized" is not
  SUNRPC's word. Terminology the subsystem itself uses is not
  coined however unfamiliar it looks, so read its files before
  cutting a term.
- A subsystem's name in prose, and in the subject-line prefix
  of a kernel patch, takes the casing that subsystem's own
  maintainers use in their subject prefixes: NFSD, SUNRPC, NFS
  uppercase; net, tls lowercase. Check `git log --oneline --
  <dir>` when unsure. Module, transport, and directory names
  keep the code's spelling (svcrdma, xprtrdma). Others write
  "nfsd" or "knfsd" for NFSD; do not match them. This overrides
  the rule about taking vocabulary from the subsystem's list
  traffic. Quoted commit subjects keep their original casing.
- Write for a reader fluent in the subsystem. Do not explain its
  own mechanics back to it. A paragraph deriving how
  cond_resched() in __release_sock() lets a syscall path
  reschedule tells netdev what netdev wrote. A slip in that
  derivation is what draws the reply. State the change and the
  constraint it operates under, then stop.
- Cut throat-clearing and hedges that do not carry information.
  Test: if removing the phrase preserves the meaning, it was
  filler. "Words to drop" below lists the ones that recur.
- Do not stack more than three nouns in a row. "RPC transport
  reconnect completion handler" makes the reader guess which
  noun modifies which. Break the stack with a preposition or a
  verb: "the completion handler for a transport reconnect."
- Short declarative sentences. A causal chain stays connected:
  "the record does not deliver a payload, so the loop never exits."
  One link per sentence, though. Spend "so" or "because" once,
  and never hang an aside off a sentence that already carries
  one. The run-on a maintainer bounces is a sentence past
  roughly 40 words carrying two or more "so"/"because"/"which"
  links. Count them before concluding a long sentence reads
  clearly. A short sentence with two links is usually better
  split, but it is not that fault. A sentence that
  enumerates rather than argues does not count, however long it
  runs. Do not
  bullet-ize reasoning that already reads clearly, and do not
  restructure prose that is already clear.
- One paragraph, one point. A reader skims a dense block and
  misses the step that mattered; a paragraph is the unit a
  reader takes in at once, and the sentence rule above does not
  save a paragraph that stacks eight short sentences about
  three different things. Under roughly six sentences or 120
  words, leave the paragraph as it stands, drafting or editing.
  Past that, give it a second read: count the topics it covers.
  One topic, however long the argument runs, stays as it is;
  cutting it mid-argument leaves a fragment that opens on a
  pronoun or a dangling "so." Two or more topics, break at the
  seam where the topic turns. The seams are the turn from the
  symptom to its cause, from the cause to the fix, and from
  what this change does to what it leaves for later, in
  whatever artifact the argument runs; in a reply, also the
  turn from one reviewer's point to the next. Let the first
  sentence of the new paragraph name what the paragraph is
  about. Where a sibling skill is loaded, the breaks its
  structure prescribes stand at any length: the commit
  message's why paragraph then its what paragraph, a block
  comment's line budget, a cover letter's ban on a paragraph
  per patch. A reply has no sibling; the seam list above is
  the whole rule. Do not fragment either: a one-sentence
  paragraph that bears the conclusion is fine, but two or more
  in a row have dropped the step that joined them. Put that
  step back as a content sentence, the fact or mechanism the
  first paragraph established and the second depends on, not a
  transition such as "This means" or "Given that," and fold
  them into one paragraph. A tone edit or the pronoun walk
  does not re-paragraph. The target is a reader who can stop
  at any paragraph break and know what was established.
- Do not announce what the next sentences will list ("Two defects
  remain.", "Three things changed.", "There are two cases."),
  whether the announcement opens the paragraph or sits inside it.
  A count followed by an enumeration is an LLM cadence, like the
  rule of three, and the sentence carries nothing the enumeration
  does not. Put the frame into the first content sentence ("After
  this series, X still ..." in place of "Two defects remain. X
  still ..."; "When X, ..." in place of "There are two cases. When
  X, ...") and let each item carry its own sentence. A lead-in
  before a true bulleted list is different: that is the colon case
  the dash rule allows, and the list is what carries the count.
  This holds when fixing a run-on: split it into content
  sentences, never into a header sentence plus content.
- Negate the verb, not the object. "The attempt does not pin a
  floor," not "the attempt pins no floor." "No" on the object
  noun is terse, but it hides the negation inside a noun phrase
  and lets a reader attach it to the noun instead of the clause:
  "pins no floor" can mean "pins a null floor." "Not" on the
  verb negates the clause and only the clause. "No" stays on a noun
  only where the noun is the subject of an active verb ("no
  caller holds the lock"), or where nothing null or empty of
  that kind can exist, so the phrase has one reading ("has no
  effect," "makes no difference"). A floor, a payload, a
  lock, or a reference can be null or empty; negate the verb.
- Every pronoun has an unambiguous antecedent: exactly one named
  noun it can point at. Count the candidates by grammar, not by
  which reading makes sense; the reader should not have to
  pick. A pronoun with no named noun fails.
  "This fixes it," "this is because," and a bare "This" opening
  a sentence after a paragraph of setup leave the reader to
  guess which of the preceding things is meant. A pronoun with
  two candidates fails the same way. In "treats a want for a
  write delegation from a client that holds a read delegation
  as a request to upgrade it," "it" has two delegations to
  choose from. Repeat the noun. "This patch" and "this series"
  name their noun and are fine. Name the antecedent in the
  sentence's own frame: in a comment or a why-paragraph, "the
  loop never exits because the socket stays locked"; in a
  commit message's what-half, the imperative does not name an
  antecedent, so "Retry the send after NFS4ERR_DELAY" replaces
  "This fixes the hang." A "which" that refers back to a whole
  clause is the same fault, and usually the second causal link
  the one-link rule forbids.
- A demonstrative on a generic noun carries the pronoun fault
  too. "That value," "that type," and "those two reasons" name
  their noun but not their referent when two values or two
  types are in play. In "nfs4_set_delegation() returns -EAGAIN
  when the delegation conflicts, but the caller discards the
  error, so that value never arrives," "that value" could be
  the error or -EAGAIN. Write the value:
  "so nfsd4_open_deleg_none_ext() never sees -EAGAIN." The same
  goes for a pro-form that is not a pronoun ("the reverse,"
  "does neither," "by then"): "A server that does neither"
  becomes "A server that supports neither upgrade nor
  downgrade." It goes as well for a bare "the client" or "the
  file" in a paragraph that has two of them: "the NFS client
  sending the OPEN," "the file being opened."
- Dashes: do not reach for an em dash when drafting. The first
  choice is always a period. Split the clauses into separate
  sentences and let each one carry its own subject and verb.
  Colons, semicolons, and parentheses are not neutral
  substitutes. A clause bolted on with any of the three is as
  strong an LLM tell as the em dash it replaced. The cases a
  period genuinely cannot handle: a colon before a true list;
  parentheses around a reference the sentence does not read
  through (a commit citation, "(patch 3)", an RFC section);
  commas around a tight appositive. A semicolon has no such
  case; write two sentences. An occasional "--" aside is fine
  on a sentence that does not carry a causal link. Density is the
  tell.
- Kernel maintainers distrust prose that reads as LLM-generated.
  The bullets above are the pass for that; do not load a
  general de-AI skill or fetch a tells catalog while drafting or
  editing. A request to soften the tone, de-AI, or humanize a
  draft is an edit under these rules, not a request for that
  audit. The catalog they draw on, for reference only, is
  Wikipedia's "Signs of AI writing": em-dash overuse,
  rule-of-three cadence, inflated symbolism, negative parallelism
  ("not X, but Y"), and the rest. Consult it, or a skill that
  packages it such as /humanizer, only when a reviewer has
  flagged a draft as LLM-written or the user explicitly asks for
  that catalog audit or invokes /humanizer. Treat what that pass
  returns as a new draft: run every bullet above and the pronoun
  walk below over it before delivering, and keep this file's
  rules where the two disagree. Known conflicts: /humanizer swaps
  a dash for a colon or parentheses (write a period instead), and
  it strips every "--" (an occasional aside stays).
- A tone edit (soften, warm up, make less blunt) changes stance,
  not voice. Name the reviewer's point before disagreeing with
  it. Recast a flat claim about the reviewer's code as the
  author's own view or a question ("I don't see where the lock
  is dropped" for "The lock is never dropped"). Thank once, for a
  specific catch. First person is right for the author's own
  position and plans ("I'll fold this into v3"); the
  component-as-subject rule governs sentences about code. A tone
  edit does not add hedges or filler ("perhaps," "it might be
  worth"), dashes, semicolons, or count announcements, and it
  leaves mechanism sentences as they were. Run the pronoun walk
  after.

## Before delivering: the pronoun walk

Stating the pronoun rules while drafting does not catch these
faults; a pass over the finished text does. Before delivering a
draft or an edit, walk the text and name the antecedent of every
pronoun (it, its, they, them, this, that, these, those, which);
every demonstrative on a noun ("this value," "that type," "those
reasons"; "this patch" and "this series" pass); every pro-form
("the reverse," "does neither," "by then," "the former," "the
latter"); and every bare role noun ("the client," "the file") in
a paragraph that has more than one of that kind. Where a second
noun could fit, replace the pronoun with the noun. Where the
antecedent is a whole clause, there is no noun to put in: split
the sentence there and state what the clause did, or in a
what-half recast it in the imperative, as the pronoun rules
prescribe.

On an edit, walk the whole text, not only the paragraph the edit
touched: an edit can add the second candidate for a pronoun in a
sentence it did not change. Change only the pronouns the walk
faults; the rest of the text stays as it was.

## Words to drop

Each term below is a symptom. The rules are the bullets above.
Finding one of these in a draft means re-read the sentence, not
swap the word. If the replacement leaves the sentence otherwise
unchanged, nothing was fixed: the term was standing in for
something the sentence never said, and that omission is what to
repair. Every entry names what the term stands in for, so the
entry is only satisfied when that thing is on the page.

This list is short on purpose. The general catalog of AI
vocabulary is not its job; that is the guide the last bullet
points to. A list long enough to check mechanically will be checked
mechanically, and the failures that draw a maintainer's reply --
run-on causal chains, coined abstractions, explaining a
subsystem to itself -- have no vocabulary to check.

- "Shape," "shaped," figuratively. Stands in for a property that
  was never named: which property of the fix, the patch, the
  path? Name that property. The literal senses stay, as in a
  waveform or a latency distribution.
- "Load-bearing." Asserts that something matters without saying
  what fails without it. Write the consequence: what breaks when
  the line is removed.
- "Honest," "honestly," as framing. Honesty is assumed, and
  labeling one point honest implies the rest are not. State the
  point.
- "Answer" in any form, for a component in this tree replying to
  a request ("the request is answered with the cached reply").
  Stands in for the component that sends the reply: the sentence
  names the request and the payload and leaves out who sends it,
  the first bullet's fault with a different verb. Name the
  component as the subject and keep the action in the verb: "NFSD
  replies with the cached reply from so_replay." Swapping in
  "replied to" while the request stays the subject fixes nothing.
  Where the subsystem's own code uses "answer" for a peer outside
  this tree ("rpcbind did not answer"), keep it; the subject there
  is already the component.
- "Say" in any form, as the verb for what a document, comment,
  commit, output message, or person reports ("RFC 7530 Section
  9.1.7 says," "the comment says"). Stands in for the force the
  source carries in the argument, which is what the reader needs
  to judge the change against: an RFC requires, permits, forbids,
  or defines; a comment or commit explains or describes; a
  reviewer asked, reported, or objected. Write that verb.
  "States" is right only for a bare citation that carries no
  force, and "claims" only where the source is in doubt. Quoted
  text keeps "says." "Say" meaning "for example" ("(say, a
  GETATTR)") is a different word and stays. The list traffic
  writes "says" freely; as with casing, that does not vouch for
  it.
- "Float" in any form, for making a proposal ("the approach
  floated in v2," "a fix floated on the list"). Stands in for the
  form the proposal took and how firm it was, which is what the
  reader needs to weigh it: a question asked in review, a
  suggestion, a patch posted to the list, a design set out in a
  cover letter. Name the source and write that verb: "a reviewer
  asked in review of v2 whether," "the v2 cover letter proposed,"
  "the author posted a fix to the list." Swapping in "proposed"
  while the sentence stays otherwise unchanged fixes nothing.
- "It's worth noting," "essentially," "importantly," "in order
  to." Do not stand in for anything. Delete the phrase and check that
  the meaning survived; it will.
