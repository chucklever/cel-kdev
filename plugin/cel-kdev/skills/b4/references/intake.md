# The maintainer intake edit

Entered from "Applying patches from lore" in SKILL.md: a
series you will carry in your own tree takes a commit-message
edit after `stg import`, on the patches the import created.
The mbox itself is imported as written.

The edit removes the `Cc: stable@vger.kernel.org` trailer and
leaves every other trailer, the message body, and the diff
untouched. The maintainer's backport judgment replaces the
submitter's after review and list discussion. Restoring the
trailer is a later, per-patch decision and is not part of
this intake; the `kernel-stable` skill covers that decision.

The command that performs the edit is local to the
maintainer's setup and is not part of this plugin, so it is
not named here. It takes stg patch names or a
`<first>..<last>` range, not an mbox path. Do not substitute
an ad-hoc rewrite: an over-broad pattern also takes a `Cc:`
the submitter meant to keep or the `Link:` that `b4 am -l`
stamped. Ask which command to run.

Run it once the whole series is on the stack. After a
conflicted import, that means after the conflicted patch has
been rebuilt and the rest of the mbox imported, because the
edit needs a clean worktree. Name every patch the import
created; `$(stg top)` covers only a one-patch series.

To check the result, record `stg id` before the edit and
compare afterward:

    git range-diff $(stg id <first>~) <recorded-id> HEAD

Every difference should be a removed
`Cc: stable@vger.kernel.org` line under "Commit message", or a
`Cc:` line that lost only that address. A dropped `Link:`
trailer, or any difference in a diff hunk, means the edit was
wrong: `stg undo` reverses it, one patch per undo.
