---
name: sashiko
description: >-
  Load when the user asks to find, read, or interpret reviews
  from the sashiko kernel-patch review bot, or when they
  reference sashiko.dev.  Also load when a lore search for
  bot reviewer output returns empty, or fetching sashiko.dev
  returns only the SPA app shell -- this skill
  covers those failure signatures and the correct retrieval
  path.  Load it also to submit a patch or series to a
  sashiko instance for review, or when a submit reports
  success but no patchset appears, a series shows up as
  several Incomplete patchsets instead of one, the
  server answers 403, or a patchset reads "Embargoed" with
  an empty reviews list.  Prefer
  over b4 and kreview when the review source is an LLM bot
  rather than a human reviewer.
---

# sashiko: submitting patches for bot review and retrieving the results

Sashiko is an agentic LLM-based kernel patch reviewer.  It
monitors lore mailing lists over NNTP for new submissions,
produces an inline-style review per patch with whatever
model the instance's `Settings.toml` `[ai]` block names
(the upstream tree ships `gemini-4-argon`; the model shows
up in the response as `model_name`), stores results in a
backend database, and optionally emails the review out.
The upstream README reports 67.3% detection of known-buggy
commits at a false-positive rate under 20%, so treat output
as a hint-generator rather than a verdict.

## CRITICAL: Do not propagate sashiko claims unverified

Roughly one in five flagged issues is spurious.  For every
finding in `inline_review`, trace the primary claim into the
code, label it "confirmed real" or "false positive" with a
one-line evidence summary, and surface both categories to
the user.  Do not quote sashiko output into commit messages,
PR comments, or review replies without that verification
step.  Do the tracing yourself, in the main session; never
delegate a verification to a subagent (see "Delegating the
work" below for why).

A finding may ground itself in a named rule (`SUNRPC-RDMA-004`,
`RCU-001`).  Those IDs come from the `masoncl/review-prompts`
guide set, which sashiko ran on at launch.  Sashiko 0.6 ships
its own prompts instead (per-subsystem maintainer notes and
code notes under `projects/linux/prompts/` in its tree), and
those carry no numbered rules, so a current review usually
cites none.  An ID that does appear came from a review run
against the guides, so never call one fabricated from memory:
the rule families are real, they are not unique to SUNRPC,
and they are greppable in a local checkout of the guides at
`$HOME/src/review-prompts/kernel/subsystem/`.  If that
directory is absent, say "I cannot locate the rule guides"
rather than treating every cited ID as ungrounded.  A rule
you do not recognize is not a rule that does not exist.
[references/rule-ids.md](references/rule-ids.md) carries the
grep, the retry that tells formatting drift from a missing rule,
and the wording for each outcome.

## CRITICAL: Do not run lore_search for sashiko output

Whether a review reaches a list is a per-list policy choice
in `projects/linux/mailing_lists.toml` (in the sashiko repo):
the `[defaults]` block sets `reply_to = []`, and each list
block names its own recipients.  Many lists opt in to
`["author", "list"]`, but others mail the review to the
author or a `cc` set alone.  linux-nfs, for one, only CCs its
maintainers, so its reviews never appear on lore.
`lore_search` with `from_patterns=["sashiko"]` or subject
searches for the bot's prose are therefore unreliable, and
an empty result proves nothing -- do not run one "to
confirm" either.  Go directly to the backend API, which
holds every review whatever the mail policy.

## CRITICAL: Do not fetch the web UI URLs

`https://sashiko.dev/#/patchset/<msgid>?part=<n>` is a
client-side SPA route. Generic web fetch tools receive only
the app shell and report "no reviews found" even when
reviews exist. Use the JSON API below instead.

## Backend API (unauthenticated)

Base URL: `https://sashiko.dev`

| Endpoint                            | Purpose                                           |
| ----------------------------------- | ------------------------------------------------- |
| `/api/patchset?id=<msgid>`          | Full patchset JSON, **includes `reviews[]`**      |
| `/api/message?id=<msgid>`           | Single message lookup                             |
| `/api/review?id=<patch_numeric_id>` | Review run log (token counts, stage traces)       |
| `/api/lists`                        | Tracked mailing lists                             |
| `/api/stats`, `/api/stats/reviews`  | Aggregate metrics                                 |

The `msgid` is the patchset cover-letter Message-ID (patch 0
of a series), URL-encoded.  The `id` parameter is
polymorphic: an integer is read as the numeric patchset id,
a value containing `-` but no `@` as the patchset's URL slug,
and anything else as a Message-ID, with or without angle
brackets.  A Message-ID with no `@` is therefore mistaken
for a slug and 404s.  The `part=<n>` in web-UI URLs is a
`part_index` used by the SPA; the API does not take it as a
query parameter.  `patches[]` is paginated: `per_page`
(alias `limit`) is capped at 100, so a series longer than
that needs `page=2` to see the rest.  `/api/review` takes
`id=<review id>` or `patchset_id=<numeric id>`.  A private
instance authenticates with an `Authorization: Bearer
<token>` header on the same routes; the public instance
needs none.

### Patchset JSON shape

```
{
  "message_id": "...",
  "model_name": "<the instance's configured model>",
  "patches": [
    { "id": <int>, "part_index": <1..N>,
      "status": null|"Reviewed"|"Embargoed"|"Failed"|"Skipped"|
                "Cancelled"|"Pending" (null until the part's review ends),
      "message_id": "...", "subject": "..." },
    ...
  ],
  "reviews": [
    { "patch_id": <matches patches[].id>,
      "status": "Reviewed"|"In Review",
      "result": "Review completed successfully." | null,
      "summary": <usually null -- prose is in inline_review>,
      "inline_review": "<git-style quoted-diff with interleaved reviewer text>",
      "model": "...", "tokens_in": ..., "tokens_out": ... },
    ...
  ],
  "id": <int: numeric patchset id -- what `cancel` takes>,
  "total_parts": <int>,
  "received_parts": <int: cover letters never count toward this>,
  "status": <patchset-level: "Fetching"|"Incomplete"|"Pending"|
             "In Review"|"Reviewed"|"Embargoed"|"Failed"|
             "Failed To Apply"|"Cancelled"|"Skipped">,
  "embargo_until": <unix seconds, or null when no embargo applies;
                    status reads "Embargoed" while this is in the future>,
  "can_view_embargoed": <bool: this caller sees reviews[] despite the mask>,
  "can_release_embargo": <bool: this caller may lift the embargo early>,
  "failed_reason": <string when status is a failure state, else null>,
  "baseline_logs": <string: the baselines tried, when apply failed; else null>,
  "baseline": <baseline ref applied onto, or null>
}
```

### One-shot retrieval recipe

`curl -fG --data-urlencode` handles URL encoding so
Message-IDs containing `+`, `&`, `%`, or stray angle brackets
reach the server intact, and `-f` turns HTTP errors into a
non-zero exit instead of feeding an HTML error page into
`json.load`.  A 404 most often means the cover Message-ID is
wrong or the series has not yet been ingested -- wait and
retry, or re-check the msgid with `b4 prep --show-info`
(strip any surrounding `<...>` before passing it in).

```bash
MSGID='20260422-case-sensitivity-v9-0-be023cc070e2@oracle.com'
curl -fsSG --data-urlencode "id=$MSGID" \
  https://sashiko.dev/api/patchset | \
  python3 -c '
import json, sys, collections, time
d = json.load(sys.stdin)
parts = {p["id"]: p for p in d.get("patches", [])}
reviews = d.get("reviews", [])
pstatus = d.get("status")
if pstatus in ("Failed", "Failed To Apply"):
    print(f"ingested, {pstatus!r}, not clean")
    print("failed_reason:", d.get("failed_reason"))
    print("baseline_logs:", d.get("baseline_logs"))
    if not reviews:
        sys.exit(0)
    print(f"NOTE: {len(reviews)} partial review(s) present despite {pstatus!r}:")
    # fall through to print the partial reviews below
elif pstatus in ("Cancelled", "Skipped"):
    print(f"terminal: patchset status {pstatus!r}; no review will be produced")
    sys.exit(0)
elif pstatus == "Embargoed":
    until = d.get("embargo_until")
    when = time.strftime("%Y-%m-%d %H:%M UTC", time.gmtime(until)) if until else "?"
    print(f"ingested, embargoed, findings withheld until {when} "
          f"(embargo_until={until})")
    if not reviews:
        sys.exit(0)
    print(f"NOTE: {len(reviews)} review(s) visible to this caller despite the embargo:")
    # fall through to print them below
elif not reviews:
    statuses = collections.Counter(p.get("status") for p in parts.values())
    print(f"patchset status {pstatus!r}; no reviews yet; "
          f"patch status counts: {dict(statuses)}")
    sys.exit(0)
for r in sorted(reviews, key=lambda r: parts.get(r["patch_id"], {}).get("part_index", 0)):
    p = parts.get(r["patch_id"], {})
    pi = p.get("part_index", "?")
    subj = p.get("subject", "(unknown patch)")
    st, res = r.get("status"), r.get("result")
    print(f"\n=== Part {pi}: {subj} ===")
    print(f"status={st}  result={res}")
    print(r.get("inline_review") or "(none)")
'
```

### Pitfall: keep the python heredoc single-quoted

The recipe relies on `python3 -c '...'` (single-quoted), so
double-quoted Python strings (`"patches"`, `"part_index"`)
inside the script reach the interpreter unmodified.  Do not
flip the quoting to `python3 -c "..."` with embedded `\"`:
when the command is issued through a wrapper that already
shell-quotes the outer string (agent shell tools, most
subprocess shells), the nested escapes collapse and Python
fails with `SyntaxError: unexpected character after line
continuation character`.  Curl then exits with error 23
("Failure writing output to destination") because its pipe
partner has gone away.  The symptom resembles a sashiko or
network failure; the root cause is the quoting change.

For scripts longer than a few lines, or any script that
needs to embed single-quoted Python literals, write the
JSON to a file and read it from a quoted heredoc:

```bash
curl -fsSG --data-urlencode "id=$MSGID" \
  https://sashiko.dev/api/patchset > /tmp/sashiko.json
python3 <<'PY'
import json
with open("/tmp/sashiko.json") as f:
    d = json.load(f)
# ... your code with any quoting style ...
PY
```

### Pitfall: an empty lore_search is not proof a patch is unposted

The CRITICAL block above ("Do not run lore_search for sashiko
output") concerns searching for the bot's **output**.  The
inverse -- searching lore for the **patch itself**, e.g. to
recover a cover Message-ID -- is fine; the trap is only in how
you read an empty result.  The local semcode lore archive
mirrors only the lists pulled into it; many subsystem lists
(linux-mm among them) are absent, and `lore_search` queries
only that local archive.  So when a patch-search comes back
empty, that reflects which lists the archive carries, not
whether the patch was ever posted.

Never turn an empty result into any claim about posting status
-- not "not posted," not "lore has no copy," not "local-only."
Phrase it as "not found in the local lore archive, which may
not mirror this subsystem's list," and leave a Message-ID hunt
at "could not locate a Message-ID" rather than escalating it
into a claim about whether the patch was posted.

There is no live fallback the agent can use: lore.kernel.org
blocks the web-fetch path, and pulling a list's public-inbox
git archive to chase one Message-ID is not worth it.  Treat an
empty local result as the end of the road for posting status --
stop there.  To recover a cover Message-ID, use the method
below.

### Finding the cover-letter Message-ID for the current series

When the user is working on a b4 prep branch:

```bash
b4 prep --show-info | grep -E '^(change-id|revision|series-v)'
```

The `series-v<N>:` line gives `<range> <msgid>`, where
`<msgid>` is the patch-0 cover Message-ID to pass as
`?id=<msgid>`.

When the series was imported into the working tree rather than
managed on a prep branch (e.g. `b4 am` piped into `stg import`),
`b4 am` and `stg import` commonly drop the `Link:` trailer, so an
absent commit trailer is not evidence the patch is local-only.
The cover Message-ID is in the `Message-Id:` header of the
b4-left `*.cover` file. Any per-part `*.mbx` id yields the cover
id by replacing the part-number field -- the `-<n>-` immediately
before the trailing hash token -- with `-0-` (e.g.
`...-v1-3-<hash>@...` -> `...-v1-0-<hash>@...`); an id already
ending `-0-<hash>@...` is itself the cover id.

## Local sashiko-cli

When the sashiko source is checked out locally (typically
at `~/src/sashiko/`), prefer the `sashiko-cli` wrapper over
hitting the JSON API directly.  Subcommands are stable and
default output is human-readable.  `show --format json`
prints the `/api/patch` body, which carries every field of
the `/api/patchset` shape above plus the run logs, with the
`/api/review_log` output added under a `review` key once the
patchset reaches a final status; so the fields named below
are all there, and so is more.  Every
subcommand except the two one-shot reviews (`sashiko-cli
local`, `sashiko review`) needs a running daemon.

Default server is `http://127.0.0.1:8080`, which is right
only when a daemon runs on this host.  Override with
`--server <url>`.  Build via
`cargo run --bin sashiko-cli -- <subcommand>` from the
sashiko source tree (`cargo run --bin sashiko -- review
[<input>]` for the one-shot review from the `sashiko`
binary), or install per the upstream README.

Before the first `sashiko-cli` call that talks to a server
(every subcommand except `local`, which never leaves this
host), find the instance in this order and stop at the
first hit: `$SASHIKO_SERVER` in the environment; a
`SASHIKO_SERVER=<url>` line in `~/.claude/LOCAL.md`.  If
neither names an instance, ask the user for the URL.  Do
not fall through to 127.0.0.1, and do not substitute
sashiko.dev: it is a different instance with its own
patchset ids, and it does not accept submits.  Pass
whatever the lookup yields as `--server <url>` on every
call.  If the value ends in `/`, drop the slash before
passing it and say the recorded line needs the same fix.
The LOCAL.md line is a note the next session reads, not an
exported variable: LOCAL.md is instruction text the harness
loads into context, so nothing sets it in the shell.  Once
the user gives a URL, suggest recording it there in that
form, without a trailing slash.  Do not suggest a
`Settings.toml` `[server]` section for this: `sashiko-cli
local` probes that section of the resolved settings file
(`$SASHIKO_CONFIG`, `./Settings.toml`, or
`~/.config/sashiko.toml`) to decide whether to submit
instead of reviewing locally (see references/submitting.md),
so setting it changes that command's behavior.

Give the URL as scheme, host, and port with no trailing
slash: `http://host:8080`, never `http://host:8080/`.  No
path either: the daemon routes `/api/...` at the root.
sashiko-cli appends `/api/...` verbatim, so a trailing slash
turns every request into `//api/...` and the daemon answers
404 Not Found with an empty body (`Submission failed (404
Not Found):` from `submit`).  A dead daemon does not answer
at all: sashiko-cli prints `Hint: Is the Sashiko server
running at <url>?` on a refused connection and never on a
404.  So a 404 from `status`, `list`, or `submit` is the
URL, not the daemon; check it before anything else.  A 404
on a single patchset lookup after other calls succeeded is
a poll-key or ingestion question (see "Confirming a submit
landed" in references/submitting.md), not the URL.

| Command | Purpose |
| ------- | ------- |
| `sashiko-cli show <id>` | Print the review for a patchset (numeric id, or `latest`).  `--watch` re-polls every 2 s until a final status, which is the right form for a background poll |
| `sashiko-cli list [filter]` | List patchsets.  The filter is a subject-or-author substring, or one of `author:`, `subject:`, `date:`, `subsystem:` followed by a value.  There is no status keyword: the help text's `pending` and `failed` examples match only subjects and authors containing those words |
| `sashiko-cli status` | Daemon status and aggregate counts |
| `sashiko-cli submit <input>` | Queue a patch for review. Only `--type mbox` ships patch content; the commit and range forms send a bare ref the daemon resolves in *its own* clone, so they review something else without failing. For a lore thread, `--type thread` with a bare Message-Id (not a URL). See "Submitting a patch" |
| `sashiko-cli local [<input>]` | Run a one-shot review in the local tree without enqueuing (defaults to `HEAD`).  Ignores `--server`; it cannot target a remote instance.  The review is a full LLM pass that routinely outruns a foreground shell call, and its stdout is the only copy of the result -- nothing is stored, so a timed-out run forfeits the paid review.  Always start it with the shell tool's background mode (`run_in_background`), never a shell `&` or a raised foreground timeout, with output redirected to a file outside the repo (the session scratchpad, when one is provided), and read that file when the run exits |
| `sashiko review [<input>]` | One-shot review from the `sashiko` binary itself, no daemon and no enqueuing (defaults to `HEAD`).  The same LLM pass and the same background rule as `sashiko-cli local`.  Takes no `--server`.  Reads committed history from the tree you are sitting in rather than a worktree; see below |
| `sashiko-cli rerun <id>` | Re-review a completed patchset |
| `sashiko-cli cancel <id>` | Cancel a `Pending` or `Incomplete` review.  Writes to a shared instance and cannot be undone -- confirm with the user first |

Neither one-shot command (`sashiko-cli local`, `sashiko
review`) touches the branch or its stack, so running either
on an stg branch is safe.  `sashiko-cli local` checks the
reviewed commits out into a throwaway worktree
(`git worktree add --detach --no-checkout` plus a reset,
removed when the run ends); the checkout you are sitting in,
its branch, and `refs/stacks/<branch>` are untouched.
`sashiko review` creates no worktree at all: it reads the
named commits with `git show` from the repository you are
sitting in and never moves HEAD.  Uncommitted edits are not
reviewed, so a fix left in the worktree is a fix the review
never sees.  It prints a WARNING to that effect when the
tree is dirty and asks `[y/N]` only when stdin is a terminal
and `--agent` is not set; under the shell tool's background
mode there is no terminal, so it warns and proceeds.  Run
`git status --porcelain` first; if anything prints, refresh
it into the patch (or commit it) before starting the run, so
the review covers the code you mean.  The `sashiko-cli local`
worktree goes under `review.worktree_dir` from the settings
file when that is set, else under `$TMPDIR` (default
`/tmp`), and a kernel checkout is larger than a stock tmpfs
`/tmp`: "unable to write file ..." with `exit=3` is that
overflow, not a patch failure.  `sashiko-cli local` takes no
worktree-directory flag, so either set `worktree_dir` in the
settings file or set `TMPDIR` on every invocation to an
on-disk directory that already exists (the shell tool resets
the environment between calls, so an `export` in one call
does not reach the next).  `--force-local` skips the
settings-file server probe described above, so the run stays
local even where a daemon is reachable:

    mkdir -p $HOME/tmp && TMPDIR=$HOME/tmp sashiko-cli local --force-local HEAD

Read the exit status as a verdict, not a health check: 0 is
a review with no high or critical finding, 1 is a completed
review that reported one, and only 3 is an error.  A
non-zero exit with a full report on stdout is the review
working as designed.

When a numeric patchset id appears in user input (e.g.,
"run `sashiko-cli show 10`"), it refers to the local
daemon's patchset id, not the public sashiko.dev id; the
two are independent.

Fall back to the Backend API only for the public sashiko.dev
deployment: reading the review of a series posted to a lore
list it tracks.  No daemon on this host is not a reason to
fall back; it is a reason to run the lookup above.  A
private remote instance goes through `sashiko-cli` too, with
`--server <url>`.

## Submitting a patch

Queueing a patch, on a local daemon or a private remote
instance, needs mbox headers the local export tools omit by
default, and most of the ways it fails report success: a
message the parser drops, a series that fragments into
`Incomplete` patchsets, and a bare `submit` that reviews the
daemon's own tree all exit 0.  Read
[references/submitting.md](references/submitting.md) before
the first `sashiko-cli submit`.  It carries the header
recipes for a single patch and for a series, which `--type`
each input form selects, the write-access gate and the token
that passes it, the poll that confirms a submit landed, and
the `received_parts` check that catches a fragmented series.

## Email delivery policy

The policy file is `projects/<project>/mailing_lists.toml`
in the `sashiko-dev/sashiko` repo (the older
`email_policy.toml` name is remapped to it).  The
`[defaults]` block is silent: `reply_to = []`,
`positive_review = "none"`, `mute_all = false`,
`embargo_hours = 0`.  A block keyed by mailing-list address
overrides any of them; `reply_to` takes `"author"`,
`"list"`, and `"recipients"`, and a block with `cc` but no
`reply_to` mails only those addresses.  A review with no
findings is mailed only where `positive_review` is set.  An
absent list-visible review is not a missing review -- check
the backend API before concluding the series was not
reviewed.

## Interpreting reviews

The `inline_review` field is markdown-ish prose with quoted
diff context interleaved with reviewer commentary.  Apply
the verify-and-label rule from the CRITICAL block above.

Replies do not reach the bot.  Sashiko is a one-shot
generator, not a conversation partner; nothing sent back is
ingested into its context.  A reply is not a dead letter
either: sashiko sets a `Reply-To`, and the public deployment
points it at `sashiko-reviews@lists.linux.dev`, so a reply
posts to an archived public list.  Decisions and rationale
belong in the cover letter or commit message of the next
revision, not in an email thread with the bot.

## Delegating the work: which model does what

The mechanical steps -- fetching and parsing the backend API
JSON, a single `received_parts` status check, and grepping a
cited rule ID under `$HOME/src/review-prompts/kernel/subsystem/`
-- need no judgment.  Run them inline by default: the
one-shot recipe already prints parsed text, and one curl or
grep costs less to run than to delegate.  Delegate only a
fetch that must be repeated or a series long enough that its
output would crowd the session.  Repeated polling is not
subagent work either: a re-poll a few minutes apart belongs
in a background shell loop, with the main session reading
the result when it lands.

When delegating, start a fresh agent (not `subagent_type:
"fork"`, which ignores `model:` and copies the whole session
into the agent), pass `model: "haiku"` to the Agent tool,
and put the Message-ID and the recipe in its prompt, since a
fresh agent has no session context.  Have the agent return
every part's `inline_review` verbatim and unsummarized, plus
the status summary, or the raw grep output.  Not raw JSON,
and not a paraphrase: the main session verifies the
finding's exact claim.  A rule-ID dispatch must tell the
agent to read `references/rule-ids.md` (absolute path) and
run all three greps it lists with `$HOME` expanded,
returning the raw output of each.  The agent does not
interpret a miss; the outcome wording is chosen in the main
session from that file.

Finding verification runs in the main session, on the
session's own model: read the flagged code yourself and
apply the verify-and-label rule from the CRITICAL block
above.  Do not hand it to a subagent.  Telling a real bug
from a plausible false positive is the hardest step in the
pipeline -- sashiko already got it wrong one time in five --
and a subagent's wrong "confirmed" label comes back looking
exactly like a right one.  This holds for a long series too,
and it overrides the general preference for delegating
broad reads: a label assigned by a subagent cannot be
audited from the main session.  A subagent may fetch the
exact hunk a finding cites and return it verbatim, but the
"confirmed real" or "false positive" label is assigned here.

## Attributing reviews in commit messages

When a patch addresses something sashiko flagged, credit the
bot with a `Reported-by: sashiko-bot <sashiko-bot@kernel.org>`
and a `Closes:` trailer, following the syzbot precedent.  Use
that address verbatim rather than reconstructing one: it is
neither the sashiko.dev domain nor the reply-to list, and
downstream tooling matches on it.  Do not reach for
`Reviewed-by:` or `Co-developed-by:`; maintainers routinely
strip them, and they overstate the bot's role given the
false-positive rate.
[references/attribution.md](references/attribution.md) carries
the `Closes:` URL forms and the `Suggested-by:` variant.

## Monitoring progress

A part's `status` is `null` until its review ends, then
`"Reviewed"` (or `"Failed"`, `"Skipped"`, `"Cancelled"`);
nothing writes `"In Review"` to a part.  Progress shows at
the patchset level: `"Fetching"` while a remote or thread
submit is still being pulled, `"Pending"` once queued, then
`"In Review"`.  For a freshly sent series it is normal for
the patchset to sit in `"In Review"` with every part `null`
for hours.  Poll `/api/patchset?id=<msgid>` rather than the
web UI.

A patchset-level `status` of `"Incomplete"` means the daemon is
still waiting for parts of the series.  Compare `received_parts`
against `total_parts` in the same response; cover letters never
count, so a healthy 8-patch series reads 8 of 8, not 9.  What a
short count means depends on how the series arrived.  One
ingested from lore arrives message by message, so the count
climbs on its own -- re-poll a few minutes later and see whether
it moves.  One submitted as a single mbox has nothing in flight,
so a short count is already the answer: it fragmented on the way
in, and the status will never clear, because it advances only as
parts arrive and nothing sweeps the row.
[references/submitting.md](references/submitting.md) covers that
failure, and the `cancel` that is the only way to clear the row.
Cancelling writes to a shared instance and cannot be undone:
confirm with the user first.

A patchset-level `status` of `"Failed To Apply"` means sashiko
ingested the series but could not construct a baseline to apply
it onto: `reviews[]` is empty and no findings exist. This state
is distinct from not-ingested (404), pending (`Fetching`,
`Pending`, or `In Review`), embargoed (below), and clean -- where "clean" means `status`
`"Reviewed"` with a populated `reviews[]` carrying zero flagged
issues. Read `failed_reason` for the cause and `baseline_logs`
for the baselines tried, in order: a `base-commit:` trailer in
the cover or patch, a tree or version tag in the subject, a
subsystem branch guessed from the touched files (the mm
branches, say), the instance's configured
`[[git.custom_remotes]]`, linux-next, then mainline master.
A `Fixes:` commit is never tried. The state is typical for a
fix that depends on an unmerged series whose base is not a
public ref; a `base-commit:` trailer naming a public commit
is the one input the submitter controls. Report it as
"ingested, failed to apply, no findings" --
never "clean." The sibling status `"Failed"` (the review errored
out) is likewise not "clean": report the status and its
`failed_reason`. Unlike `"Failed To Apply"`, a `"Failed"` run can
still carry partial `reviews[]` from parts that completed before
the error, so surface those findings rather than discarding them.
The terminal statuses `"Cancelled"` (review cancelled) and
`"Skipped"` (sashiko declined the series) likewise never become
clean: they produce no further findings, so report the status
rather than advising a re-poll.

A patchset-level `status` of `"Embargoed"` is a mask, not a
review state. The stored status is `"Reviewed"`; while
`embargo_until` lies in the future, sashiko reports
`"Embargoed"` to a caller without maintainer standing on the
series and empties `reviews[]`. The same mask applies to
each `patches[].status`; `failed_reason` passes through
unmasked. The embargo
comes from `embargo_hours` in that same policy file: the
lowest value among the matched list blocks wins, preferring
a block whose `subject_prefixes` match, and the `[defaults]`
value applies only when no matched block sets one.  Lists
that set it use a day.  It holds back findings so the
subsystem's maintainers see them first. A review that completes with zero findings is
released by a worker that runs every few seconds, so a
patchset that still reads `"Embargoed"` more than a minute
after its last part finished has findings waiting behind the
mask. Report the
recipe's line as printed, with its release time as a date and
time rather than an epoch integer -- never "clean," and never
"no review found" or "pending." The unauthenticated public
API never has standing, but a token-bearing call to a private
instance can: the response then carries `can_view_embargoed:
true` and a populated `reviews[]` under the same
`"Embargoed"` status, and the recipe prints those reviews.
Unlike the terminal statuses, this one clears on its own when
`embargo_until` passes, or earlier if a maintainer releases
it. That wait is hours, not minutes: do not start a polling
loop for it. Give the user the release time and stop; the
lookup is a single curl when they come back. A private
instance with no embargo policy returns `"Reviewed"` and the
full `reviews[]` for the same series.

## Privacy

The web UI is public: anyone with the cover-letter
Message-ID can read the reviews.  Confirm with the user
before sharing a sashiko.dev URL externally.

## Reference files

- [references/submitting.md](references/submitting.md) --
  queueing a patch or series: the mbox headers, which `--type`
  each input form selects, the write-access gate, and
  confirming a submit landed
- [references/rule-ids.md](references/rule-ids.md) --
  verifying a rule ID a finding cites before reporting on it
- [references/attribution.md](references/attribution.md) --
  the commit trailers that credit the bot
