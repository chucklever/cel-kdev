# Submitting a patch to a sashiko instance

Loaded from the sashiko skill.  For retrieving and interpreting
a review once it exists, for the patchset JSON shape, and for
the status vocabulary this file refers to, see `SKILL.md`.

## Submitting a patch

`submit --type mbox` is the path for a local daemon and a
private remote instance alike, and the only one: it is the
sole input form that ships patch content.  The `remote` and
`range` forms ship a bare ref that the daemon resolves with
`git rev-parse` in *its own* clone -- true of a local daemon
too -- so a local sha either fails to resolve or resolves to
different code and comes back as a clean review of something
else.  A bare `submit` with no input and no pipe defaults to
`remote HEAD` and does exactly that.  The `thread` form is
different again: it takes a Message-Id and fetches that series
from lore, so it reviews what was posted rather than anything
in the local tree.  `--baseline` is read on the mbox path
only; the other three drop it without a word.

Auto-detection picks `thread` only for an input carrying an
`@` and no slash, and falls back to `remote` for anything else
that is not an existing file.  A lore URL has slashes, so it
lands on `remote` and the daemon tries to `git rev-parse` the
URL.  Pass `--type thread` with the bare Message-Id instead.

The daemon parses an mbox as email, so it needs the headers a
mailed patch carries, and the local export tools omit them.
A missing header fails silently: the submit exits 0 and hands
back an ID.  The access gate does not -- the CLI prints
`Submission failed (403 Forbidden):` and exits 1 -- and an
unresolvable `--baseline` surfaces later, as a `Failed To
Apply` patchset (see "Monitoring progress" in `SKILL.md`).
Read the exit status before polling: otherwise a 403 reads as
the parse drop below and sends you to re-mint headers that
were never the problem.

**Give `--baseline` a commit the daemon's own clone can
resolve, and settle that before exporting.**  A patch sitting
on unposted work has to be rebased onto a public ref first
(`stg rebase <public-ref>`).  Rebasing after the export
invalidates the mbox, so the export has to be redone.

**Add a `Message-Id` to a single patch.**  `git format-patch`
does not write one by default;
`git send-email` adds it at send time.  Sashiko's parser drops a
message without one, and the drop leaves no client-visible
trace, because the inject path creates no placeholder
patchset row.  The HTTP 200 `accepted` and the returned ID
mean only that the event reached the daemon at the moment of
return.  Client-side, the only evidence is the row's absence
from `sashiko-cli list` (see "Confirming a submit landed");
the daemon log carries the positive signal, `Parse error for
unknown: No Message-ID header`.

`--thread` makes git write the header.  Prefer this over
inserting the header by hand (`stg email format` is a wrapper
that passes options through to `git format-patch` with `-G`,
so the same flag works there too):

```bash
git format-patch --thread=shallow -o <dir> -1 <commit>
POLLID=$(sed -n 's/^[Mm]essage-[Ii][Dd]: //p' <dir>/0001-*.patch | head -1)
[ -n "$POLLID" ] || { echo "no Message-Id in the export" >&2; exit 1; }
POLLID=${POLLID#<}; POLLID=${POLLID%>}   # the id to poll with, below
sashiko-cli --server <url> submit --type mbox \
    <dir>/0001-*.patch --baseline <public-commit>
```

`<url>` takes no trailing slash (`http://host:8080`); a
trailing slash makes every request `//api/...` and the
daemon answers 404 Not Found with an empty body.  A 404
from `submit` itself, or from `list`, is that slash, not a
missing record: fix the URL before reading any 404 below.

Git spells the header `Message-ID` and b4 spells it
`Message-Id`.  Sashiko lowercases before matching, so both
ingest -- but a case-sensitive `grep` or `sed` written
against one silently finds nothing in the other's output.

**Thread every part of a series.**  Grouping keys on
`In-Reply-To` alone; `References` is parsed and stored but
never consulted.  `b4 prep --format-patch` writes a
`Message-Id` but neither threading header, and it offers no
way to ask for them: that path calls b4's exporter with
threading hardcoded off.  The `--thread` above is a
`git format-patch` option and does not reach it.  So a
concatenated mbox ingests cleanly and still fragments into
one `Incomplete` patchset per message.  The unthreaded
fallback cannot rescue it: it compares the substring before
the first `-` in the Message-Id and requires more than 10
characters.  That holds for `git send-email` ids
(`20231025202513.12358-2-...`) and not for b4's
date-prefixed ones
(`20260815-recall-any-keep-count-v5-1-<hash>@kernel.org`,
whose prefix is the 8-character `20260815`).  Point each
part at the cover:

```bash
b4 prep --format-patch <dir>
# Match either spelling.  This path writes Message-Id, but b4
# writes Message-ID on others, and a miss here is silent: the
# awk below adds no header and the mbox still looks well-formed.
COVER=$(sed -n 's/^[Mm]essage-[Ii][Dd]: //p' <dir>/0000-*.patch | head -1)
[ -n "$COVER" ] || { echo "no cover Message-Id under <dir>" >&2; exit 1; }
POLLID=${COVER#<}; POLLID=${POLLID%>}   # the id to poll with, below
# Match all four digits.  000[1-9] reads as "every part but the
# cover" and is not: it stops at 0009, so a series of ten or
# more loses parts 10 and up -- landing as the Incomplete
# patchset this recipe exists to avoid.
for f in <dir>/[0-9][0-9][0-9][0-9]-*.patch; do
    case "${f##*/}" in 0000-*) continue ;; esac
    awk -v c="$COVER" \
        '!d && /^[Mm]essage-[Ii][Dd]:/ {print; print "In-Reply-To: " c;
                                        print "References: " c; d=1; next}
         {print}' \
        "$f"
done | cat <dir>/0000-*.patch - > <dir>/series.mbox
# Two checks.  The message count catches a lost part.  It does
# not catch an unthreaded one -- an mbox the awk left untouched
# passes it -- so count the In-Reply-To headers too, one per
# part but the cover.
NPARTS=$(ls <dir>/[0-9][0-9][0-9][0-9]-*.patch | wc -l | tr -d ' ')
[ "$(grep -c '^From ' <dir>/series.mbox)" = "$NPARTS" ] \
  || { echo "series.mbox is missing parts" >&2; exit 1; }
[ "$(grep -c '^In-Reply-To: ' <dir>/series.mbox)" = "$((NPARTS - 1))" ] \
  || { echo "parts are not threaded to the cover" >&2; exit 1; }
sashiko-cli --server <url> submit --type mbox \
    <dir>/series.mbox --baseline <public-commit>
```

`b4 send -o <dir>` writes threaded messages and skips all of
this, but it patatt-signs first and dies on a gpg pinentry
timeout in a non-interactive shell.  Adding the two headers
by hand touches nothing b4 tracks; do not reach for
`--no-sign` without the user's say-so.

For a series that is not on a b4 prep branch, skip the loop
entirely -- `git format-patch --cover-letter --thread=shallow
-o <dir> <base>..<last>` threads every part against the cover
in one command.  `<base>` is the commit *below* the first
patch: a git range excludes its left end, unlike the
inclusive patch-name range `stg email format` takes.  Two
things remain.  Fill
in the `*** SUBJECT HERE ***` placeholder the generated cover
carries, and concatenate: `submit --type mbox` reads one
file, so submitting the parts one at a time recreates the
fragmentation this recipe avoids.

```bash
git format-patch --cover-letter --thread=shallow \
    -o <dir> <base>..<last>
# edit <dir>/0000-*.patch to replace *** SUBJECT HERE ***
cat <dir>/[0-9][0-9][0-9][0-9]-*.patch > <dir>/series.mbox
POLLID=$(sed -n 's/^[Mm]essage-[Ii][Dd]: //p' <dir>/0000-*.patch | head -1)
[ -n "$POLLID" ] || { echo "no cover Message-Id under <dir>" >&2; exit 1; }
POLLID=${POLLID#<}; POLLID=${POLLID%>}   # the id to poll with, below
sashiko-cli --server <url> submit --type mbox \
    <dir>/series.mbox --baseline <public-commit>
```

**A remote instance may reject writes.**  `submit`, `rerun`,
and `cancel` are gated on a bearer token, not on where the
request comes from: the daemon ignores the source address,
so a loopback tunnel to the host changes nothing.  Read
endpoints stay ungated, so an instance that answers
`/api/stats` can still refuse a submission.  The `submit`
403 carries no body; `rerun` and `cancel` return a one-line
reason.

The token that passes the gate is the daemon's local
operator token.  On every start the daemon writes a random
secret to `.sashiko-local-token` beside its database file,
readable only by its own user, and that token grants
`ingest`, `cancel`, and `review`.  When sashiko-cli runs on
the daemon host with the same `Settings.toml`, it reads that
file itself and sends the token on every call; nothing to
pass.  From any other host, read the file on the daemon host
and pass its contents as `--token <secret>` or
`SASHIKO_API_TOKEN=<secret>`.  Getting the token needs shell
access on the daemon host, the same access the old loopback
tunnel needed.  Do not reach for `sashiko-cli token create`:
the token it mints carries bug access only and is refused for
`submit`, `rerun`, and `cancel` outright.

The other way through is a signed-in identity listed in the
daemon's `[server.acl]` `ingest` list (`cancel` and `review`
for the other two).  Every list is empty by default, so an
unlisted address gets nothing however it signed in, and
sashiko-cli has no sign-in command, so this path is for the
web UI.  A daemon started with `--enable-unsafe-all-submit`
accepts every caller, which removes the only access control
on queueing for every client.  That is the user's call: ask
before proposing it, and only for a trusted LAN.

A 403 that survives a correct token is the separate
`read_only` check (daemon started with `--no-api`), which
fires first and leaves reads working.  Nothing client-side
clears it.

The public `https://sashiko.dev` deployment is not a submit
target: its token file is not yours to read, and its ACL does
not list you.  It ingests from the lore lists it tracks; a
review there means posting the series to one of them.
Everything here is for a private instance you or the user
runs.

**`sashiko-cli local` does not target a remote instance.**
Its server-vs-local decision probes `server.host:port` from
the settings file, ignoring `--server` throughout.  Every
sashiko command, the daemon included, resolves that file the
same way: `$SASHIKO_CONFIG` if set, else `Settings.toml` in
the current directory, else `~/.config/sashiko.toml` (under
`$XDG_CONFIG_HOME` when that is set).  So a `[server]` block
in the user config file steers `local` just as a cwd
`Settings.toml` does.  `--force-local` and `--agent` both
skip the probe.  The submit it builds then passes a local
filesystem *path* the remote daemon cannot resolve.  Run
where no settings file configures a server, it reviews
locally and says nothing about it.  Use `submit --type mbox`.
Every other subcommand resolves its server the same way when
`--server` is absent: `$SASHIKO_SERVER`, then the resolved
settings file, then `http://127.0.0.1:8080`.  A settings
file that exists but fails to parse aborts the CLI before any
command runs.  The source tree's own `Settings.toml` names
port 8080 on `::`, so a `cargo run` from there targets
`http://[::1]:8080`.

## Confirming a submit landed

The poll key depends on how many patches the mbox carried.
`submit --type mbox` prints an inject ID of the form
`sashiko-inject-<ts>-<rand>@sashiko.local`; capture it.  A
single-patch mbox is keyed on the patch's own Message-Id,
and the inject ID 404s for it forever.  A multi-patch mbox
is keyed on the inject ID, and the cover's own Message-Id
404s instead, though any part's Message-Id also resolves,
since the lookup falls back to the patches table.  (Older
servers keyed differently; on one, poll whichever id the
other form uses.)  Poll `/api/patchset?id=<id>`; the lookup
tries the id with and without angle brackets, so either
spelling works, but the recipes above leave the stripped
mbox id in `$POLLID` for the single-patch case.  A remote or
range submit prints the ref itself as its ID and creates a
`Fetching` placeholder at once, so that lookup answers 200
with status `Fetching` rather than 404 until the daemon has
pulled the series.

When both 404 after a submit that exited 0, read the stored
key back rather than declaring the message dropped in
parsing:

```bash
sashiko-cli --server <url> list          # match on subject and submit time
sashiko-cli --server <url> show <n> --format json   # <n>: the numeric `id`
                                                     # list prints (what cancel
                                                     # takes), or `latest`
```

After a resubmit, several rows share the subject; take the
highest numeric id, or `show latest`.  The JSON `message_id`
field is the id to poll with.  The same JSON carries
`status`, `baseline`, and the `received_parts`/`total_parts`
pair.  Only when the patchset is absent from `list` as well
was the message dropped in parsing.

`/api/stats` lags: the daemon refreshes those counters on a
60-second loop, so a direct `/api/patchset` lookup returns a
record the counter has not yet counted.  Do not read the
counter as an empty queue.

For a series, compare `received_parts` against `total_parts`.
Both are fields of the same `/api/patchset` response, so the
poll above already carries them, as does `sashiko-cli show
<id> --format json`.  The text output of `show` renders
neither field; pass `--format json`.
Cover letters never count toward `received_parts`, so a
healthy 8-patch series reads 8 of 8, not 9.  Fewer means the
threading failure above.

Redoing a failed submit is safe: `b4 prep --format-patch`
mints a fresh Message-Id suffix on every run, so the
corrected series lands as a new patchset rather than
colliding with the first attempt.  The wreckage stays,
though.  Nothing sweeps `Incomplete` -- the status changes
only when the missing parts arrive -- and there is no delete
route and no CLI delete.  `sashiko-cli cancel <id>` flips the
row to `Cancelled` and is the whole cleanup story; it is
allowed from `Incomplete` without `--force`.  `<id>` is one
numeric patchset id -- there is no range form -- the same
`id` field of the `/api/patchset` response that `show` took
above, not the Message-Id you polled with.  A status that cannot be
cancelled comes back HTTP 200 `not_modified` with exit 0, so
a loop reports success while cancelling nothing.  Cancelling
writes to a shared instance and cannot be undone: confirm
with the user before any `cancel`, one id or many.
