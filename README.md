# GitlinkQuay 1.0

[配布ZIPをダウンロード](./GitlinkQuay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline recursive Git dependency availability audit

A superproject's commit records an exact submodule commit ID, not the submodule's files. The root and first-level dependency commits may be locally available while a deeper submodule is missing. Or .gitmodules may contain a stale path, two names for the same path, or no URL. A root Git archive can succeed without the dependency payloads.

GitlinkQuay audits the committed tree, native .gitmodules mapping, and local object availability along explicitly specified dependency chains. It distinguishes mapping issues, absent/wrong-type commits and incomplete tree/blob snapshots. It reads trusted, closed local Git directories and prints JSON; no fetch, clone, checkout, init, repository writes, release or archive generation by the application.

## Run

Python 3.10+ (standard library), Git with --no-lazy-fetch, --no-optional-locks and config --blob (tested Git 2.56.1/2.47.3 Linux). No accounts, paid packages or network. The ZIP includes small synthetic bare repositories.

    python gitlink_quay.py examples/complete-plan.json
    python gitlink_quay.py examples/missing-nested-plan.json
    python gitlink_quay.py examples/config-problem-plan.json
    python gitlink_quay.py examples/incomplete-snapshot-plan.json

Successful audit exits 0 even with review_required; read status. Invalid plan/global bound/overall execution error exits 1. Unavailable individual local nodes are reported without treating them as complete.

For your own trusted closed copies, create a plan with the exact commit ID and explicit Git metadata directories (bare repository or an ordinary .git directory; not the working tree root or linked worktree's .git file). Replace the placeholder:

    {
      "root_gitdir": "root.git",
      "root_commit": "FULL_LOWERCASE_OBJECT_ID",
      "modules": [
        {"chain":["deps/core"],"gitdir":"core.git"},
        {"chain":["deps/core","vendor/leaf"],"gitdir":"leaf.git"},
        {"chain":["other"],"gitdir":"leaf.git"}
      ]
    }

Relative paths resolve against the plan folder. A chain is the array of consecutive Git path strings in distinct repositories: ["deps/core","vendor/leaf"] is not the flat parent path deps/core/vendor/leaf. Explicit local stores must be supplied; do not infer their identity from the URL or the current working tree. No raw URLs or repository directory paths are emitted.

## Receipt

- Node: chain and expected full commit, explicit store supplied, SHA-1/SHA-256, commit status, tree OID/snapshot status, tree-entry count, missing/wrong-type ordinary objects, .gitmodules status/issues, child links.
- available_commit/missing_commit/wrong_object_type/object_format_mismatch/repository_unavailable/not_supplied: actual Git object inspection, not a branch-head assumption.
- complete/root_tree_unavailable/tree_walk_failed/object_incomplete/not_checked: native tree traversal and expected type checks of ordinary tree/blob objects. Gitlink commit IDs are checked in their explicit child repositories, not assumed present in the parent. A commit may exist while its regular blob does not.
- mapped/missing_mapping/incomplete_mapping/ambiguous_mapping/mapping_unavailable: whether a unique valid path and exactly one nonempty URL are available in committed .gitmodules. No URL is resolved, connected, authenticated, or output. Extra settings like branch/update are not evaluated.
- config_issues: missing/duplicate/invalid path or URL, distinct names for the same path, configured path without a gitlink, unsupported non-submodule key. No .gitmodules is fine if no gitlinks exist. Even a mapping issue may have independently confirmed local commit availability. A malformed config cannot establish reliable mapping.
- unused_repo_mappings: explicit chains never visited, for example behind an unavailable parent. These are reported separately and do not alone change observed_complete.

observed_complete means every reached node has the expected commit, all listed ordinary tree/blob object IDs are locally available with expected type, gitlink mappings are unique/complete, and no configuration/node/depth issue occurred. **Not full object-integrity, history, origin, checkout, remote availability or release certification.**

## Examples

- complete: deps/core -> vendor/leaf and other -> same leaf repository. Four node observations.
- missing-nested: root/core and other available but nested leaf store not supplied; no fetch.
- config-problem: commits available, root mapping incomplete/ambiguous, orphan path.
- wrong-type: expected gitlink ID is a blob in supplied local repository.
- incomplete-snapshot: commit and tree available, regular blob absent in one separate leaf repo.
- native-archive-control: native Git root TAR regular files include .gitmodules/root.txt, not nested dependency payloads. Comparison only.

## Limits and safety

Use trusted, closed copies: Git is not a complete malicious-repository sandbox. Explicit ordinary bare/.git directories, full lowercase 40/64-hex OIDs and UTF-8 Git paths ≤512 bytes with no control, empty/dot/dotdot/.git/backslash components. Linked worktrees, alternate stores, symlinked HEAD/config/objects and local config includes refused. No working-tree/uncommitted .gitmodules, local .git/config URL comparison, remote/relative URL resolution, branch policy, or dependency autodiscovery.

Native Git built-ins only: replace refs and optional locks disabled, system/global config excluded, ambient GIT_* env stripped, lazy fetch disabled, allowed transport list empty, terminal prompts disabled. Committed .gitmodules is read as a bounded local blob and parsed using config --no-includes. Malformed/NUL/non-UTF8 or symlinked .gitmodules reported. No external URL or helper invoked by app. Object type availability does not verify all payload hashes/decompression, commit ancestry, LFS media, checkout materialization or source provenance.

Plan and .gitmodules/local config ≤64 KiB; ≤64 supplied chains, 65 reached nodes incl. root, depth ≤8, 4096 tree entries per node and 20,000 total, native command 15 s timeout and 4 MiB returned stdout. Depth excess is reported as unresolved edge; total count bound refuses instead of silently truncating. No repository changes or archive extraction/export.

Tested Linux Python 3.12, local Git 2.56.1/2.47.3 including SHA-256 root, missing objects, replace refs and native archive refusal of a symlinked .gitmodules. Live production remotes, other OS, LFS, complete history and checkout behavior not tested.

## Sources and distinction

[Git gitsubmodules](https://git-scm.com/docs/gitsubmodules) explains a gitlink's expected commit and .gitmodules mapping. [Git gitmodules](https://git-scm.com/docs/gitmodules) describes path/URL and symlink restriction. [Git options and environment](https://git-scm.com/docs/git) documents no-lazy-fetch and protocol control. GitlinkQuay uses the actual native tree/type/config commands and adds a recursive dependency-status receipt with explicit local stores and no fetch.

ArchiveBeacon (saved README inspected) compares regular release archive payload under export-ignore, export-subst and conversions. GitlinkQuay instead inspects gitlink dependencies and object availability, not archive membership or attribute effects. IgnoreLatch concerns ignores, CodecLatch encoding and EolBerth line endings. Saved artifact titles Gitlink/Submodule and Masanori-Spec repository search git submodule gitlink found no matching work (limited inventory, not novelty or demand proof).

## Verification

    python tests/oracle.py
    python tests/oracle.py --git /usr/bin/git
    python tests/guards.py
    python tests/guards.py --git /usr/bin/git

Each native Git engine: 48 generated cases, 126 nodes, 78 gitlinks, 402 tree entries; 6 observed_complete and 42 review_required, 48 exact source-repository file manifests unchanged; 3 missing commits, 3 wrong object types, 3 format mismatches, 6 missing supplied stores, 3 incomplete snapshots, 15 unused mappings. Native root archive controls 15, native refusal of symlink .gitmodules 1, guard/control CLI invocations 42. Oracle builds native synthetic Git trees/commits/configs and compares a separately constructed expected recursive graph, statuses, exact path sets and unchanged source file hashes. Reports in verification/.

The fixture generator needs a fresh directory with examples moved aside; it creates small synthetic bare stores, including a deliberately missing blob and an isolated synthetic quarantine file outside examples. No user's repo is affected.
