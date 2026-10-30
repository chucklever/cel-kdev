# stg command reference

## Creating and updating patches

| Task | Command |
| ---- | ------- |
| Create new patch | `stg new <name> -m "message"` |
| Create with Signed-off-by | `stg new <name> -s -m "message"` |
| Update current patch (working tree) | `stg refresh` |
| Update current patch (staged only) | `stg refresh --index` |
| Update current patch (specific files) | `stg refresh <file1> <file2>` |
| Update a non-current patch | `stg refresh -p <patch-name>` |
| Update a non-current patch and its message | `stg refresh -p <patch-name> -f <msgfile>` |
| Update current patch and replace its message | `stg refresh -m "msg"` / `-f <msgfile>` |
| Edit current patch message | `stg edit --file <path>` |
| Edit message and diff | `stg edit --diff --file <path>` |
| Track a new file | `stg add <file>` |

`stg refresh` picks up all changes to already-tracked files
automatically. `stg add` is needed only to place a new file
under version control for the first time.

The `-s` form adds a `Signed-off-by` only when a sign-off is
actually wanted; it is not a default to apply by hand. When
`stgit.autosign` is unset, omit it unless the user explicitly
asks for one (see the `stgit.autosign` pitfall in SKILL.md).

`stg refresh -m`/`--file` replaces the whole message the way
`stg edit --file` does and, like it, does not autosign: the
replacement text must carry the trailer the patch already
had, and none if it had none (see the `stgit.autosign`
pitfall in SKILL.md). Use `stg edit --file` when only the
message changes; `stg refresh` always folds modified tracked
files into the patch as well. To keep the message and add
only a trailer, `stg edit -s <patch>` appends it without
touching patch content; `stg refresh -s` does the same for
the top patch but also folds the worktree into it.

`stg refresh -p` on an applied `<patch>` pops and re-pushes
every patch above it: a change adjacent to lines those
patches touch fans out into the conflict cascade described
in "Editing a non-top patch cascades conflicts on re-push"
in SKILL.md, which asks you to price that cost with the user
first. It is the default route for a file edit bound for an
applied patch (see "Folding into an applied patch with
`stg refresh -p`" in SKILL.md). `-p` also accepts an
unapplied patch but aborts on any merge difficulty there,
so `stg goto <patch>`, edit, refresh is the reliable route
for an unapplied target or when the stack must move anyway.

## Combining patches

Do not use `stg squash`: it deletes its input patches and
discards their `stg log` history. Fold the patch instead --
see "Combining patches: avoid stg squash" in SKILL.md.

## Navigation

**Use `stg goto <patch-name>` to move the stack position
without reordering patches.** `stg push` and `stg pop` with
no arguments step one position in series order. The named
forms `stg push <name>` and `stg pop <name>` reorder the
series (see "Reordering by named push/pop" below). For any
navigation task -- "go to patch X," "step through the stack,"
"walk the series" -- use `stg goto`, `stg push` / `stg pop`
with no name, `stg push -n N`, or `stg push -a`. Reach for
the named forms only when the explicit intent is to change
the order of patches in the series.

| Task | Command |
| ---- | ------- |
| Go to specific patch | `stg goto <patch-name>` |
| Pop top patch | `stg pop` |
| Push next patch | `stg push` |
| Pop all patches | `stg pop -a` |
| Push all patches | `stg push -a` |
| Push N patches in order | `stg push -n N` |
| View series | `stg series` |
| View series with descriptions | `stg series -d` |

### Reordering by named push/pop

| Task | Command |
| ---- | ------- |
| Reorder + apply patch | `stg push <patch-name>` |
| Reorder + unapply patch | `stg pop <patch-name>` |

`stg push <name>` does not push patches in series order up to
`<name>`; it lifts that single patch over any intervening
unapplied patches and applies it on top, silently reordering
the series so the named patch sits ahead of patches that
originally preceded it. Likewise `stg pop <name>` pops only
the named patch, leaving patches that were applied above it
still applied -- again a reorder, not a step. Walking a stack
this way lifts patches ahead of their prerequisites and
produces phantom merge conflicts on later pushes. Reach for
these forms only when reordering is the goal; for navigation
use `stg goto`, `stg push -n N`, or `stg push -a`.

## Listing patches for shell loops

`stg series` prefixes each line with a status marker
(`>` current, `+` applied, `-` unapplied). For shell loops,
strip the prefix with `--noprefix` and filter with the flags
below:

| Flag | Output |
| ---- | ------ |
| `--noprefix` | Patch names only, no marker column |
| `--applied` | Limit to applied patches |
| `--unapplied` | Limit to unapplied patches |
| `--all` | Include hidden patches too |
| `-d` / `--description` | Append commit subject -- human reading only; breaks `for p in $(...)` word-splitting |

```bash
# All applied patch names (oldest first)
for p in $(stg series --applied --noprefix); do ... done

# All unapplied patches still to push
for p in $(stg series --unapplied --noprefix); do ... done
```

Always pass `--noprefix` for scripting. Do not strip the
marker with `awk '{print $2}'` or `cut -c3-` -- the marker
column is variable width during operations.

## Viewing patches

| Task | Command |
| ---- | ------- |
| Show message + diff | `stg show <patch-name>` |
| Show message only | `stg show -O --no-patch <patch-name>` |
| Show diff only | `stg diff -r <patch-name>~..<patch-name>` |
| Combined diff across patches | `stg diff -r <first>~..<last>` (endpoints are patch names or `{base}`, not git revisions) |

## Inspecting metadata

| Task | Command |
| ---- | ------- |
| Commit log for a patch | `stg log <patch-name>` |
| Files changed by a patch | `stg files <patch-name>` |
| Patches that modify a file | `stg patches <file-path>` |
| Stack base of the current branch | `stg id {base}` |
| Stack base of another branch | `stg id --branch <branch> {base}` |
| Series of another branch | `stg series --branch <branch>` |

`--branch <name>` is a per-subcommand option, not a global
one: `stg -b <branch> ...` and `stg --branch <branch> ...`
are rejected with "unexpected argument". Exactly these
commands take it: `id`, `series`, `show`, `log`, `top`,
`patches`, `export`. `diff` and `files` do not; for another
branch's diff or file list, resolve the commit with
`stg id --branch <branch> <patch>` and hand it to git. It
reads the other branch without switching to it; to change
that stack, switch with `stg branch <name>` first.

## Reordering

| Task | Command |
| ---- | ------- |
| Move toward base (earlier) | `stg sink <patch-name>` |
| Move toward top (later) | `stg float <patch-name>` |
| Move to specific position | `stg sink --to <target> <patch>` |

## Deleting and renaming

| Task | Command |
| ---- | ------- |
| Delete a patch | `stg delete <patch-name>` |
| Delete multiple patches | `stg delete <patch1> <patch2>` |
| Rename a patch | `stg rename <old-name> <new-name>` |

## Initializing and finalizing

| Task | Command |
| ---- | ------- |
| Initialize stg on branch | `stg init` |
| Convert bottom N patches to commits | `stg commit -n <N>` |
| Convert all applied patches | `stg commit -a` |
| Turn N git commits into patches | `stg uncommit -n <N>` |

`stg commit` finalizes patches into the base without
consulting any remote, so it is not how you retire a patch a
remote has taken -- see [retiring.md](retiring.md) for that.

## Undo and redo

| Task | Command |
| ---- | ------- |
| Undo last operation | `stg undo` |
| Redo last undone operation | `stg redo` |
| Undo N operations | `stg undo -n <N>` |

## Repairing

```bash
stg repair
```

Reconciles stack metadata with git state after an
accidental raw git operation.

After a reset onto a far-advanced upstream, repair converts
the commits between the old base and the new HEAD into
applied patches and unapplies the local patches HEAD can no
longer reach. That intermediate state is expected; finish
the recovery:

```bash
stg series -d    # applied set must be upstream commits only
stg commit -a    # fold the upstream commits into the base
stg push -a      # replay the local patches on top
```

The conversion is not guaranteed to be complete. Repair
walks first parents down from the new HEAD and stops at the
first merge commit, so it reaches the old base -- and
patchifies everything in between -- only when that path is
merge-free. A mainline reset target rarely is: the walk
stops early, creates no patches at all, and leaves every
local patch unapplied with the new HEAD as the base. That
outcome needs no `stg commit -a`; push the local patches
back on and the recovery is done.

Check the series before committing. Repair keeps a patch
applied when its commit is still reachable from the new
HEAD, which happens when the reset target already carries
some of your patches -- a topic branch you pushed, or a
maintainer tree that took your commits verbatim. `stg commit
-a` then finalizes those patches into the base and drops
them from the series, so when an applied entry is a local
patch, commit the upstream commits by count (`stg commit -n
<N>`) instead.

See the raw-reset section of recovery.md for the full
procedure and the three `stg series -d` cases.

## Rebasing

```bash
stg rebase <new-base>
stg rebase --merged <new-base>   # when upstream has your patches
```

Use `--merged` whenever the new base may already carry your
patches: a maintainer merged part of the series, or -- the
more frequent case outside kernel work -- you pushed to your
own remote and are catching the stack up. Those patches go
empty instead of conflicting; follow with `stg clean` to
remove them. See [retiring.md](retiring.md).

## Importing

| Task | Command |
| ---- | ------- |
| Import from mbox | `stg import -M <file.mbx>` |
| Import single mail file | `stg import -m <file.eml>` |
| Import single patch | `stg import <file.patch>` |
| Import mbox from stdin | `stg import -M` |

## Picking and folding

| Task | Command |
| ---- | ------- |
| Pick from another branch | `stg pick -B <branch> <patch>` |
| Pick a commit by SHA | `stg pick <committish>` |
| Fold diff into current patch | `stg fold <file.diff>` |

Run `stg refresh` after `stg fold`.

## Exporting

| Task | Command |
| ---- | ------- |
| Export to directory | `stg export -d <dir>` (files named `<dir>/<patch>`, no suffix) |
| Export with `.patch` suffix | `stg export -p -d <dir>` (`-e <ext>` for another suffix) |
| Export numbered | `stg export -n -p -d <dir>` (`NN-<patch>.patch`) |
| Export to stdout | `stg export -s` |

Pass `-p` whenever a tool will read the exported files by glob: a
plain export names each file after its patch with no suffix, so
`<dir>/*.patch` matches nothing. `<dir>/*` is not a substitute:
stg also writes `<dir>/series` there.

## Email

**Formatting:**

| Task | Command |
| ---- | ------- |
| Format all applied patches | `stg email format -a -o <dir>` |
| Format with cover letter | `stg email format --cover-letter -o <dir>` |
| Format version 2 | `stg email format -v2 -o <dir>` |
| Custom subject prefix | `stg email format --subject-prefix="PATCH net-next" -o <dir>` |
| Mark as RFC | `stg email format --rfc -o <dir>` |

**Sending:**

| Task | Command |
| ---- | ------- |
| Send patches | `stg email send --to <addr> <dir>/` |
| Dry run | `stg email send --dry-run <dir>/` |
| Reply to prior message | `stg email send --in-reply-to <msg-id> <dir>/` |

## Splitting a patch

1. `stg goto <patch-name>`
2. `stg spill --reset` -- empties the patch and leaves the
   changes unstaged in the worktree. Plain `stg spill` leaves
   them all staged, so the `--index` refresh in step 4 takes
   everything back into the first patch and the next patch
   comes out empty. If a plain `stg spill` already ran,
   recover with `stg refresh --index`, which folds the staged
   set back into the empty patch and leaves the index clean;
   then `stg spill --reset`. Do not reach for `git reset` (the
   raw-git guard blocks it) or `stg reset --hard` (it discards
   the worktree, spilled changes included).
3. Stage the first portion. Whole files: `git add <file>...`.
   Individual hunks: `git diff > <tmp>`, cut `<tmp>` down to
   the hunks that belong in this patch, then
   `git apply --cached <tmp>`. Never `git add -p`: it prompts,
   and a non-interactive shell cannot answer it. Staging here
   is the deliberate exception to "do not `git add` before
   `stg refresh`" -- the `--index` refresh in step 4 is what
   makes the staged set, and only the staged set, this
   patch's content.
4. `stg refresh --index` -- leaving the unstaged remainder
   out is the point here, so the second-column `M` entries
   `git status --short` reports are expected, not a warning.
   Never substitute `--force`: it folds every remaining
   portion into this patch.
5. `stg new <next-name> -m "message"`
6. Repeat 3-5 for each portion after the first. The last
   portion takes no `git add`: a bare `stg refresh` sweeps
   every still-unstaged change into it. Run that bare refresh
   only for the last portion.
7. `stg push -a`

## Inserting a patch mid-series

1. `stg goto <predecessor>`
2. `stg new <name> -m "message"`
3. Make changes and `stg refresh`
4. `stg push -a`

## Cleaning up

```bash
stg clean      # remove empty patches
stg spill      # empty the current patch; changes stay staged
               # and in the worktree (--reset leaves them
               # unstaged -- see "Splitting a patch")
```

Patches go empty on their own after `stg rebase --merged`
picks up the work upstream took; `stg clean` is the step that
drops them. See [retiring.md](retiring.md).
