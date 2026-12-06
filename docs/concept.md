# Concept: git as an access path

This page is the reference concept of `i3cm-git`. It describes the existing access paths, how
i3cm objects map onto git, the core question, the four approaches considered, and what a
decision between them needs. The approaches are presented as equals; the numbering is for
reference only and is not a ranking. Statements marked *to be verified* are conclusions of the
design work that experiments still have to confirm.

Terms of the kernel used here: an **order** is one atomic change (one transaction); a **version**
is the state of an object after an order, numbered from the tenant's sequence; a **part** is an
object that belongs to a whole (a page of a document, an attachment); a **room** carries rights
that apply to everything below it; **profiles** bundle the rights an account holds in a room. A
**session** is a shared working folder in a tenant: agents and people work on the same tree of
files, with the same profiles at its root; sessions belong to the wiki workflow of the
[start prompts](https://github.com/i3cm-org/i3cm-start/tree/main/prompts). A *finding* is a
reported rule violation across several files that does not block a write; `i3cm session commit`
refuses while findings are open.

## 1. The core question

i3cm checks every change on the server. Objects have types and parts, they live in rooms that
carry permissions, and every change creates a new version copy-on-write; nothing is overwritten.
The server decides at the end of an order: either the whole change is valid and becomes a new
version, or it is rejected.

git works differently. A commit is made on the client, without the server, but it is an
intermediate state that the next push transfers to the server. A push transfers all commits since
the last common state, not only the last one. From this follows the premise, a requirement the
maintainers have stated and not one of the options:

> **Every state that can reach the server must be valid in i3cm's terms.**

The open question is only where and when that is checked.

| Place | Who decides | Consequence |
|---|---|---|
| when a file is written | the server, through the mounted file system | every file is checked before a commit takes it up; rules across several files are reported as findings |
| when a commit is made | the server, called by a tool on the client | a commit only exists once the server has accepted it |
| when a push arrives | the server, through the git protocol | the server must check every transferred commit, or refuse pushes that carry unchecked intermediate states |

A commit is made without the network. Any binding check at commit time therefore needs either
the mounted file system or a tool on the client. A check at push time needs the server.

## 2. The existing access paths

| Path | What it is | Where checks and integrity live |
|---|---|---|
| HTTP API | `POST /v1/orders` and its short forms | The order is the transaction: rights, hooks, final state, all or nothing. Concurrency through `expectVersions` or `If-Match`, otherwise `version.changed`. No transaction across orders. `"dry_run": true` checks everything and rolls back. |
| Mounted file system (FUSE) | the objects of a tenant as files and folders, in views by type | Every close of a written file is one order. A rejected write fails on `fsync` or `close`; many programs ignore errors on close, so often only `/.i3cm-errors` at the root of the mount shows it. Rules across several files are findings; `i3cm session commit` refuses while findings are open. |
| Command-line tools | `i3cm` tools that call the server directly | Every call is one order. `sed -i` over many files is one order: all or nothing. |

git is not one of these paths today. A session can be exported to git as a read-only mirror
from outside; inside the mount there is no `.git`, and `git init` there is an error; a two-way
synchronisation with git is not provided. Approach 3 is bound by these rules; approaches 1, 2
and 4 would need them changed in the kernel's session design (open,
[decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).
The closest model is the module studio, which writes the state of a module repository in one
order and leaves versions, branches and merges to git.

## 3. Mapping onto git

This mapping applies to every approach that builds a git tree from i3cm objects. It is a sketch;
the layout is *to be verified*.

### 3.1 Terms

| i3cm | Property | git |
|---|---|---|
| object | its id is its address, a path is not | path; identity through `_id` in the front matter |
| object file | `<name>.md` next to a folder `<name>/`, front matter with `_id`, `_type`, `_room` | blob |
| file of a session | kept byte for byte | blob, one to one |
| type(s) | `type:` as a list; attaching and detaching follow from the difference | field in the front matter |
| part | belongs to its whole; content stored as a blob by `sha256` and size | blob under `<name>/…`, possibly Git LFS |
| reference | named in the front matter | text in the front matter |
| room | rights apply downwards | repository or folder; git knows no rights per path |
| version | number of the tenant's sequence, per object | commit over the whole tree |
| order | one transaction | commit or push: this is the core question |
| frozen state of a session | read-only snapshot | annotated tag |

An order gives all objects it changes the same version number. In the direction server to git it
corresponds to exactly one commit; orders made on other paths appear as generated commits in the
order of the tenant's sequence. In the direction git to server this holds only if every commit
becomes an order of its own.

### 3.2 Layout of a repository

The cut is open; the working assumption is one repository per session (see
[decision 0005](decisions/0005-one-repository-per-session.md)). Within a session:

```
/                      root of the session
  _type/<type>.md      type files of the session
  <folder>/<name>.md   file of the session: front matter and main text
  <folder>/<name>/     parts, derived full texts
  .gitattributes       generated: "* -text" (byte fidelity)
  .gitignore           generated: transient names
```

`refs/heads/main` is the live state; frozen states become tags, proposed in the form
`refs/tags/<name>`. Not in the tree:
generated files (indexes, lists of findings), because they change with every order of someone
else; objects outside the session, because the right to read them can end; subscriptions.

### 3.3 Rules at the boundary from git to i3cm

These apply wherever a git state is turned into orders: on the server at push time, in a tool on
the client, or in a hook. Working assumption of this concept, not a decision: refuse rather than change silently,
because every silent change separates the client from the server (*to be verified*).

| Case | Handling |
|---|---|
| name not in Unicode NFC; names that differ only in case | refuse |
| symbolic link, submodule, executable file | refuse |
| line endings | no conversion; `* -text` |
| empty folder | git does not know it; folders appear with their first file |
| deleted, then created again with the same name and type in the same folder | revives the object |
| second file with the same `_id` | new object, reported as a finding |
| rename | identity through `_id`, otherwise the path in the base commit |
| generated paths, transient names | refuse |
| comment in the front matter, unknown attribute, wrong value type | refuse as a write error |
| rules across several files | accept, report as a finding |
| valid front matter in a non-canonical form | accept; the server shows the canonical form |
| frozen content or part changed | refuse (`object.frozen`) |
| git author | stays text; what counts is the account of the token |

### 3.4 What maps badly

1. **The server changes what it accepted.** Canonical front matter, names in their current form,
   hooks that write in the same order, counters. The server then does not show exactly the state
   that was transferred.
2. **Rights per reader.** Versions a reader may not see appear as hidden. Within a session the
   rights on its files are uniform; readers who may not see old versions get only a shallow clone
   (*to be verified*).
3. **Redaction**, as things stand today, changes all versions of an object in place and freezes
   them; redaction itself is still under discussion. Rewriting git history to redact is ruled
   out (see [decision 0003](decisions/0003-history-is-never-rewritten.md)).
4. **Large content** of up to 16 GiB per object; git handles this badly.

## 4. The approaches

Each approach follows the same structure: idea, where the check happens, answer to the core
question, what is good, what it costs, open points. The length of a list is not a weighting.
Judgements of benefit and cost are conclusions of the design work and *to be verified*.

### 4.1 Approach 1: the server speaks the git protocol and checks on push

**Idea.** A service speaks git's smart HTTP protocol (`git-upload-pack`, `git-receive-pack`).
Agents use plain `git`, also offline until they push. A push is turned into orders.

**Where the check happens.** On the server, at push time, before the push is accepted (for
instance in a `pre-receive` hook). The server sees all commits of a push and can check them
together or one by one; it never sees commits that are not pushed.

**Answer to the core question.** Three variants:

- *1a, one commit per push.* The server accepts exactly one new commit whose only parent is the
  current `main`; otherwise it refuses with a hint (`git reset --soft origin/main && git
  commit`). Every state on the server is checked.
- *1b, a push as one order.* Any number of commits, checked together; only the last state is
  checked. Intermediate commits end up on the server without their own check. Notes can mark
  them but cannot block them: every clone can check them out.
- *1c, a chain of orders.* Each commit becomes its own order with its own version, and the
  whole chain runs inside one transaction. It cannot be pre-checked with a dry run, because
  commit n depends on the state after commit n−1; therefore it needs a change to the kernel,
  which today has no transaction across orders. A variant without the chain, applying each
  commit as a separate order, would face partial failure: if a later commit is rejected, either
  the push fails as a whole although earlier commits are already applied, or the ref moves up to
  the last accepted commit. With a plain `pre-receive` hook a ref is accepted or refused as a
  whole, so the second behaviour needs a replacement for the receiving side (*to be verified*).

**What is good** (*to be verified*). git unchanged; no new tool on the client. A rejection arrives synchronously as
a git error message with text and exit code (`remote: …`). A push is atomic over many files,
like `sed -i` on the mount. Conflicts the git way: if `main` has moved on, the client refuses
("fetch first"), then `git pull --rebase`; on the server `expectVersions` per object from the
base commit.

**What it costs** (*to be verified*). Problems show up at push time, not at commit time. Each variant pays in its
own way: 1a a new habit (push after every commit, or squash locally), 1b unchecked intermediate
states, 1c needs a change to the kernel. The git history on the
server is state and must live in a versioned repository object holding refs and packs, otherwise it is missing from the backup. Generated commits for orders from other
paths need an account that may read the files and their old versions in every session. No merge on
the server.

**Open points.** The order (files, pack, ref) runs before the ref is updated on disk; if that
update fails, the order stands anyway. So the versioned object would have to be authoritative and
the disk only a cache; parallel pushes then fail on `expectVersions` ("fetch first"). How one
operation writes with the agent's rights and as the carrier of the git state at the same time.
Whether existing git libraries offer a usable server side. All *to be verified*.

### 4.2 Approach 2: a git-like tool on the client checks each commit

**Idea.** A git-like tool on the client, where "commit" sends the change to the server as an
order with the agent's token and only completes if the server accepts it. Locally there is an
ordinary repository for `log`, `diff` and branches.

**Where the check happens.** On the server, at commit time, called by the tool.

**Answer to the core question.** A commit exists only once the server has accepted it. There is
no unchecked state. Commit and push coincide.

**What is good** (*to be verified*). Every commit is checked when it is made; agents see the server's verdict at
that moment, not later. Every commit is one order, so git history and i3cm versions match. The
server needs no git and keeps no git history outside the versions.

**What it costs** (*to be verified*). Agents work with a git-like tool, not with git itself,
and have to learn it. The tool may amount to re-creating git, because `--amend`, `rebase`,
`cherry-pick` and `merge` also create commits and would have to be checked too. A commit needs
the network.

**Open points.** Which git commands the tool must cover. Where changes of others come from: a
`pull` of the tool that creates commits locally from orders of other paths.

### 4.3 Approach 3: a tool on top of the mounted file system

**Idea.** The git working tree is the mount of the session. The git directory lies outside the
mount and is addressed only through `GIT_DIR` and `GIT_WORK_TREE`, so no `.git` appears in the
mount. git serves locally for history, branches and diffs, or a tool on top offers these
git-like operations. There is no remote: the mount *is* the server. The approach is bound by the
rule that there is no `.git` inside the mount and leaves the read-only export unchanged
([decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).

**Where the check happens.** On the server, when files are written through the mount, as today.
Rules across several files are checked when the session is committed (`i3cm session commit`),
for instance from a git commit hook.

**Answer to the core question.** There is no push, so nothing carries intermediate states to the
server. What is in the working tree is already on the server and checked. The question shifts to:
is a state with open findings valid? Today: yes, as a finding.

**What is good** (*to be verified*). It builds on an existing, checked path and needs no new state on the server;
no separate git server. No git history on the server; redaction only concerns local
repositories, as with an export. Access is that of the mount.

**What it costs** (*to be verified*).

- It needs the mounted file system (`/dev/fuse`), which is not available everywhere, for
  instance in many containers.
- The server decides per file write, not per commit; a "commit" only groups writes, and writes
  across many files are not atomic.
- Rejections on close often do not reach the program; git notices nothing.
- `.gitignore` and `.gitattributes` in the mount would be files of the session; they belong in
  `info/exclude` and `info/attributes` under `GIT_DIR`.
- Generated files and the canonical front matter appear in `git status`; `git add -A` hits paths
  the mount refuses.
- Orders of other agents appear as local changes; `git commit -a` takes them into the local
  history under one's own name.
- `checkout`, `reset`, `stash` and switching branches write many files: each an order, not
  atomic, some refused; switching a branch changes the live state for all members.
- git history and versions are separate, and every agent has its own history.

**Open points.** Which git commands are allowed in the mount. Whether log and diff tools of the
session can replace local git. How a rejection is reported when `git checkout` writes 200 files.

### 4.4 Approach 4: mixed forms

**Idea.** Combine a binding check with an earlier, optional one. Examples:

- *4a, pre-check plus push.* A `pre-commit` hook sends the index as an order with
  `"dry_run": true` ("would this be accepted?"); the push stays binding (approach 1).
- *4b, mounted working tree plus push into a server repository.* The mount checks writes, the
  push supplies the git history.
- *4c, approaches 1 and 3 side by side.* git for agents with network and without the mounted
  file system, the mount for everyone else; one mapping (section 3) for both.
- *4d, a hook that pushes after every commit* (with approach 1 or 2), so that git as usual gets
  a check per commit without a dedicated tool.

**Where the check happens.** Advisory on commit, binding on the server at push or write time.

**Answer to the core question.** Only as good as the binding part. The intermediate-state
question of approach 1 remains unless every commit is pushed.

**What is good** (*to be verified*). Early feedback without a required new tool; git works as usual.

**What it costs** (*to be verified*). Two places to build and maintain. git does not install hooks on clone,
`--no-verify` skips them, and `pre-commit` does not run on `rebase`, `cherry-pick` or `merge`:
the pre-check gives feedback, not a guarantee. In 4b, agent A changes `x.md` through the mount
while agent B pushes a change to `x.md` on an old base commit; the push fails ("fetch first" or
`version.changed`) although B saw nothing of A in the git log until a generated commit appears.
4c doubles the build. In 4d, if the server rejects, a local commit remains that the hook cannot
take back; behaviour without network is open.

**Open points.** Whether a mixed form carries the costs of both parts. Who sees which rejection.

## 5. Comparison

A neutral summary of sections 4.1 to 4.4. It states properties, not weights.

| Criterion | 1 server git (1a / 1b / 1c) | 2 git-like tool | 3 tool on the mount | 4a pre-check + push |
|---|---|---|---|---|
| where the check happens | push | commit | write | push; early on the client |
| unchecked states on the server | no / yes / no | no | no (findings possible) | as 1 |
| feedback to the agent | synchronous | synchronous | error log of the mount | synchronous, early |
| git history and versions | match / intermediate commits without version / match | match | separate | as 1 |
| git history on the server, in the backup | yes, as a versioned object | no | no | as 1 |
| service account reading all sessions | yes | yes, for `pull` | no | as 1 |
| merge on the server | no | no | not applicable | no |
| works offline | yes | no | no | yes |
| atomic over many files | yes | yes | no | yes |
| needs `/dev/fuse` | no | no | yes | no |
| new state on the server | git repository object | no | no | git repository object |
| changes to the kernel | no / no / yes (chain of orders) | no | no | no |
| git commands to cover | none (protocol) | all that create commits | all that write the tree | none |
| noise in diff and status | low | low | generated files, canonical front matter, changes of others | low |
| redaction affects | server history | local repositories | local repositories | server history |

## 6. What a decision needs

**Criteria**, unordered and to be weighed:

- Does the approach meet the core requirement (no invalid state on the server)?
- How natural is it for agents, measured by errors and questions back?
- What does it mean for redaction, rights per reader and backup?
- What do building and running it cost; does it need a change to the kernel or new state on the
  server?

**Experiments:**

- **E1.** The same wiki task through (a) git with one commit per push, (b) git with any number of
  commits per push, (c) the mount with local git. Observed: commits per push, rejections, whether
  agents understand the messages.
- **E2.** A working tree on the mount with `checkout`, `reset`, `stash`, `add -A` and branch
  switches: what works, what fails, what reaches the agent.
- **E3.** `git http-backend` with a `pre-receive` hook and dry runs: feasibility, failure modes,
  parallel pushes.
- **E4.** Session logs of existing agents: how often do they commit and push?
- **E5.** A prototype commit command as a thin wrapper; the list of git commands that create
  commits (`rebase`, `--amend`, `cherry-pick`, `merge`) and what the wrapper must intercept.
- Mixed forms 4b and 4c need no experiment of their own; they follow from E1 to E3.

**Measurements:** time of a push or commit with 1, 100 and 20 000 files; time of clone and fetch
with generated commits over 1 000 and 100 000 orders; share of pushes with more than one commit.

**What the kernel might need**, depending on the approach (preliminary, not requested yet):

- the changes of a room in the order of the tenant's sequence, with rights checked and with the
  account that made them (approaches 1, 2, 4);
- free metadata on an order (commit id, message), readable in the list of versions (1, 2);
- confirmation that a dry run passes all hooks of ordinary orders and the checks of the session
  (1, 4a);
- a chain of orders with a version per step (only 1c).

## 7. Open points

### 7.1 The core question

Sections 1 and 4; recorded in [decision 0004](decisions/0004-where-integrity-is-checked.md).

### 7.2 The cut

Probably one repository per session, to be weighed against one per room or one per view
([decision 0005](decisions/0005-one-repository-per-session.md)).

### 7.3 Redaction

History is never rewritten to redact
([decision 0003](decisions/0003-history-is-never-rewritten.md)). How redaction works on the git
path is open and belongs to the general discussion on redaction in i3cm. Ways seen so far, all
*to be verified*:

| Way | What stays stored | Hashes, tags, frozen states | Backup |
|---|---|---|---|
| (a) no git history on the server (approaches 2, 3) | old content in the agents' local repositories, as with an export | unchanged locally | not affected |
| (b) pointers instead of content: the tree carries `_id` and version, the bytes come through the API | only pointers in git | stable | pointers deliver redacted content after a restore |
| (c) shallow clones only | packs with old content on the server, not delivered | stable | packs in the backup with old content |
| (d) no history before an anchor: the repository starts at a fixed state, older versions stay reachable only through the API | nothing before the anchor in git | stable from the anchor on | not affected before the anchor |
| (e) wait for the general discussion | depending on the form | depending on the form | depending on the form |

Way (b) costs a filter on the client and breaks `git diff` for such files.

### 7.4 Further open points

- **Rejected commits.** How a rejection is reported, and what the agent does next.
- **The way back.** How the agent learns that the server shows a change differently from how it
  was sent. Options: refuse unless byte-identical (does not tolerate writing hooks); a follow-up
  commit on top that `git pull --ff-only` fetches (matches git usage); rewrite the transferred
  commit (needs `--force`; ruled out if the rule of decision 0003 applies to history in
  general). On the mount the server's form
  always shows, as a local change in `git status`.
- **Force-push and rebase of pushed commits.** Decision 0003 rules out rewriting history to
  redact. Whether the rule applies to history in general, and thus whether the server refuses
  non-fast-forward pushes, is open; so is how this looks on each approach.
- **Branches, merge and reset.** Whether agents need branches, merges and a reset to an earlier
  state within a session, and how each approach would offer them.
- **Relation to the session export and the mount.** Whether the git path is an additional
  writing path next to the read-only export, replaces it, or is only the tool on top of the mount
  ([decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).
- **Large folders.** How the approaches behave with many files and large parts; whether Git LFS,
  partial clone or sparse checkout help. git and i3cm hash content differently, so their hashes
  never match.
- **Type changes in one order.** Turning working files into objects of a module changes types in
  one order; on approach 1 this is a generated commit, on 2 and 3 it is open.
- **Existing sessions.** From when on history appears when a repository is created for a session
  that already exists.
