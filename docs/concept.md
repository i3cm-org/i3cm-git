# Concept: git as an access path

This page is the reference concept of `i3cm-git`. It describes the existing access paths, how
i3cm objects map onto git, the core question, the four approaches considered with their
variants, and what a decision between them needs. The approaches are presented as equals; the
numbering and lettering are for reference only and are not a ranking. Statements marked *to be
verified* are conclusions of the design work, or technical claims about git, that experiments
still have to confirm.

Terms of the kernel used here: a **tenant** is a separate data space on an i3cm server with its
own objects, accounts and version sequence; an **order** is one atomic change (one transaction);
a **version** is the state of an object after an order, numbered from the tenant's sequence; a
**part** is an object that belongs to a whole (a page of a document, an attachment); a **room**
carries rights that apply to everything below it; **profiles** bundle the rights an account holds
in a room. A **session** is a shared working folder in a tenant: agents and people work on the
same tree of files, with the same profiles at its root; sessions belong to the wiki workflow of
the [start prompts](https://github.com/i3cm-org/i3cm-start/tree/main/prompts). An **i3cm hook**
is a rule that runs on the server inside an order and may write in that order; it is not a
**git hook** (`pre-commit`, `pre-receive` and so on), which is a script run by git. A
**write error** refuses a change; a **finding** is a reported rule violation across several files
that does not block a write; `i3cm session commit` refuses while findings are open.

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

*Valid* has two levels, because the kernel allows intermediate states with findings:

- A state with a **write error** (for instance an unknown attribute, a changed frozen part, a
  refused name) is invalid. It must not reach the server; the change is refused.
- A state with a **finding** (a rule across several files is violated) is valid. It is accepted
  and the finding is reported; `i3cm session commit` refuses while findings are open.

The open question is only where and when that is checked.

| Place | Who decides | Consequence |
|---|---|---|
| when a file is written | the server, through the mounted file system | every file is checked before a commit takes it up; rules across several files are reported as findings |
| when a commit is made | the server, called by a tool on the client or through a mount under the git directory | a commit only exists once the server has accepted it |
| when a push arrives | the server, through the git protocol or a remote helper | the server must check every transferred state, refuse pushes that carry unchecked intermediate states, or keep only states it has checked |

A commit is made without the network. A conclusion of the design work: a binding check at the
moment of the commit needs the mounted file system, a tool on the client, or a client-side
extension of git (a hook such as `reference-transaction`, or a remote helper); hooks can be
skipped and must be installed. Otherwise the commit is a local proposal and the check happens at
push time on the server. Each approach answers this differently: approaches 3a and 3b give up the
commit as the point of the check (the server checks every write); approach 2a and variant 1a make
commit and push one step; variant 3c checks the commit itself through a mount; approach 1 and
approach 2b check transferred commits on the server; and variant 1d treats the commit as a local
proposal and the push as a submission.

## 2. The existing access paths

| Path | What it is | Where checks and integrity live |
|---|---|---|
| HTTP API | `POST /v1/orders` and its short forms | The order is the transaction: rights, i3cm hooks, final state, all or nothing. Concurrency through `expectVersions` or `If-Match`, otherwise `version.changed`. No transaction across orders. `"dry_run": true` checks everything and rolls back. |
| Mounted file system (FUSE) | the objects of a tenant as files and folders, in views by type | Every close of a written file is one order. A rejected write fails on `fsync` or `close`; many programs ignore errors on close, so often only `/.i3cm-errors` at the root of the mount shows it. Rules across several files are findings; `i3cm session commit` refuses while findings are open. |
| Command-line tools | `i3cm` tools that call the server directly | Every call is one order. `sed -i` over many files is one order: all or nothing. |

git is not one of these paths today. A session can be exported to git as a read-only mirror
from outside; inside the mount there is no `.git`, and `git init` there is an error; a two-way
synchronisation with git is not provided. Approaches 3a and 3b are bound by these rules; variant
3c touches them in a different way; approaches 1, 2 and 4 would need them changed in the kernel's
session design (open,
[decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).

The closest model is the module studio, the command-line tool for developing modules: it writes
the state of a module repository into a development tenant in one order and leaves versions,
branches and merges to git.

`i3cm session commit` is already a commit point with a check today: it records a state of the
session and refuses while findings are open. For every approach it is open whether a push sets
such a commit point, and whether a push is accepted while findings are open.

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
corresponds to exactly one commit; orders made on other paths appear as generated commits, sorted
by the tenant's sequence. In the direction git to server this holds only if every commit becomes
an order of its own.

### 3.2 Layout of a repository

The repository boundary is open; the working assumption is one repository per session (see
[decision 0005](decisions/0005-one-repository-per-session.md)). Within a session:

```
/                      root of the session
  _type/<type>.md      type files of the session
  <folder>/<name>.md   file of the session: front matter and main text
  <folder>/<name>/     parts, derived full texts
  .gitattributes       generated: "* -text" (byte fidelity; approaches 1 and 2)
  .gitignore           generated: transient names (approaches 1 and 2)
```

On the mount (approach 3) these two files would be files of the session; there they belong in
`info/attributes` and `info/exclude` under the git directory.

`refs/heads/main` is the live state; frozen states become tags, proposed in the form
`refs/tags/<name>`. Not in the tree: generated files (indexes, lists of findings), because they
change with every order of someone else; objects outside the session, because the right to read
them can end; subscriptions.

### 3.3 Rules at the boundary from git to i3cm

These apply wherever a git state is turned into orders: on the server at push time, in a tool on
the client, in a remote helper, or in a hook. Working assumption of this concept, not a decision:
refuse rather than change silently, because every silent change separates the client from the
server (*to be verified*).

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

1. **The server changes what it accepted.** Canonical front matter; references in the front
   matter that show the current names of their targets; i3cm hooks that write within the same
   order; counters. The server then does not show exactly the state that was transferred.
2. **Rights per reader.** Versions a reader may not see appear as hidden. Within a session the
   rights on its files are uniform; readers who may not see old versions get only a shallow clone
   (*to be verified*).
3. **Redaction** is the only defined intervention into stored content: it purges content from
   existing versions and records a new backup entry; its form is still under
   [discussion](https://github.com/orgs/i3cm-org/discussions/21). Rewriting git history, to
   redact or for any other reason, is ruled out (see
   [decision 0003](decisions/0003-history-is-never-rewritten.md)).
4. **Large content** of up to 16 GiB per object; git handles this badly.

## 4. The approaches

Each approach follows the same structure: idea, where the check happens, answer to the core
question, what is good, what it costs, open points. The length of a list is not a weighting.
Judgements of benefit and cost, for every approach alike, are conclusions of the design work and
*to be verified*. Variants are listed under their approach; the letters are not a ranking.

### 4.1 Approach 1: the server speaks the git protocol and checks on push

**Idea.** A service speaks git's smart HTTP protocol (`git-upload-pack`, `git-receive-pack`).
Agents use plain `git`, also offline until they push. A push is turned into orders.

**Where the check happens.** On the server, at push time, before the push is accepted (for
instance in a `pre-receive` hook). The server sees all commits of a push and can check them
together or one by one; it never sees commits that are not pushed.

**Answer to the core question.** Six variants:

- *1a, one commit per push.* The server accepts exactly one new commit whose only parent is the
  current `main`; otherwise it refuses with a hint: squash locally (`git reset --soft origin/main
  && git commit`), or push commit by commit (`git push origin <sha>:main` for each commit in
  turn, in a loop). Every commit becomes its own order, and every state on the server is checked.
- *1b, a whole push as one order.* Any number of commits, checked together; only the last state
  is checked. This variant does not meet the premise as described: intermediate commits reach the
  server's history unchecked, and marking them (for instance with git notes) does not keep a clone
  from checking them out. It stays listed for comparison, and in case a way is found to keep such
  commits out of the server's history.
- *1b′, cumulative dry run.* Like 1b, but each intermediate tree is checked as a difference from
  the base to tree n in a dry run; only the final state is written as an order. Limits: checks
  that depend on the transition, such as i3cm hooks and counters, are not covered by a dry run of
  the difference; the effort grows with the number of commits (*to be verified*).
- *1c, a chain of orders in one transaction.* Each commit becomes its own order with its own
  version, and the whole chain runs inside one transaction: all or nothing. It cannot be
  pre-checked with a dry run, because commit n depends on the state after commit n−1. It needs a
  transaction across orders, which the kernel does not have today.
- *1c′, a chain without a common transaction, partial acceptance.* Each commit is applied as an
  order of its own, one after the other. If a later commit is refused, the ref moves to the last
  accepted commit and the push reports the refusal; after `fetch`, `origin/main` is an ancestor of
  the local branch. With a plain `pre-receive` hook a ref is accepted or refused as a whole, so
  this needs a replacement for the receiving side (*to be verified*).
- *1d, a submission ref.* The agent pushes to `refs/for/main` instead of `main` (the pattern of
  review servers; on the server through the `proc-receive` hook, git 2.29 and later, *to be
  verified*). The server applies the final tree as one order and creates its own commit on
  `main`; the transferred commits are not kept. The server's history contains only checked
  states. The client must `fetch` and `reset` afterwards; its local history is not the server's.

**What is good** (*to be verified*). git unchanged; no new tool on the client. A rejection
arrives synchronously as a git error message with text and exit code (`remote: …`). A push is
atomic over many files, like `sed -i` on the mount. Conflicts the git way: if `main` has moved
on, the client refuses ("fetch first"), then `git pull --rebase`; on the server `expectVersions`
per object from the base commit.

**What it costs** (*to be verified*). Problems show up at push time, not at commit time. Each
variant pays in its own way: 1a a new habit (squash or push commit by commit); 1b unchecked
intermediate states; 1b′ checks that do not cover transitions, and n dry runs per push; 1c a
transaction across orders in the kernel; 1c′ a replacement for the receiving side and pushes that
are only partly applied; 1d a `fetch` and `reset` after every push and a local history that
differs from the server's. With 1a, if the server adds a follow-up commit (section 7.4) or other
paths write in between, `main` is ahead of the local state after a push, and the next push needs
`git pull --rebase` first. The git history on the server is state and must live in a versioned
repository object holding refs and packs, otherwise it is missing from the backup. Generated
commits for orders from other paths need an account that may read the files and their old
versions in every session. No merge on the server. The server refuses non-fast-forward pushes
([decision 0003](decisions/0003-history-is-never-rewritten.md)).

**Open points.** The order (files, pack, ref) runs before the ref is updated on disk; if that
update fails, the order stands anyway. So the versioned object would have to be authoritative and
the disk only a cache; parallel pushes then fail on `expectVersions` ("fetch first"). How one
operation writes with the agent's rights and at the same time updates the repository object that
holds the git state. When generated commits appear, and races between them and a push. Whether
existing git libraries offer a usable server side. All *to be verified*.

### 4.2 Approach 2: a tool on the client translates git work into orders

**Idea.** Software on the client turns git work into orders of the HTTP API, with the agent's
token. The server needs no git. Two variants:

- *2a, a git-like tool on the client.* A tool where "commit" sends the change to the server as an
  order and only completes if the server accepts it. Locally there is an ordinary repository for
  `log`, `diff` and branches.
- *2b, a remote helper `git-remote-i3cm`.* git itself stays unchanged; the remote has a URL of the
  form `i3cm::https://…`, and git hands `fetch` and `push` to the helper, which translates them
  into API orders. On push it sends each commit as an order of its own and can stop at the first
  refused commit; `origin/main` then stands on the last accepted commit. On fetch it creates
  commits locally from the versions on the server.

**Where the check happens.** On the server, through the HTTP API: in 2a at commit time, called by
the tool; in 2b at push time, per commit, called by the helper.

**Answer to the core question.** In 2a a commit exists only once the server has accepted it;
there is no unchecked state, and commit and push coincide. In 2b every transferred commit is
checked as its own order; a refused commit stops the push and never reaches the server.

**What is good** (*to be verified*). Every commit becomes one order, so git history and i3cm
versions match. The server needs no git and keeps no git history outside the versions; no
account that reads all sessions is needed, because commits are created on the client with the
agent's token. In 2a agents see the server's verdict at the moment of the commit. In 2b agents
use plain git including `rebase` and `--amend`, work offline until they push, and get partial
acceptance without a transaction across orders.

**What it costs** (*to be verified*). A program to install on the client. In 2a agents work with
a git-like tool, not with git itself, and have to learn it; the tool must cover all git commands
that create commits (`--amend`, `rebase`, `cherry-pick`, `merge`), and a commit needs the
network. In 2b commit hashes must be the same in every clone, either because the helper creates
commits deterministically from the versions, or because the commit id is stored with the order
(section 6).

**Open points.** Which git commands 2a must cover. Where changes of others come from in 2a: a
`pull` of the tool that creates commits locally from orders of other paths. How 2b keeps hashes
stable across clones and helper versions.

### 4.3 Approach 3: on top of the mounted file system

**Idea.** The session is mounted, and the server checks what is written through the mount. Three
variants:

- *3a, a tool on top of the mounted file system with git-like operations.* It builds on the
  existing session commands (`i3cm session log`, `diff`, `commit`) and on the session's commit
  point: history, differences and the return to an earlier state of the session, offered in a
  form agents know from git.
- *3b, plain git over the mount.* The git working tree is the mount of the session. The git
  directory lies outside the mount and is addressed only through `GIT_DIR` and `GIT_WORK_TREE`, so
  no `.git` appears in the mount. git serves locally for history, branches and diffs.
- *3c, the mirror image: the git directory on a mount.* The working tree is local; the git
  directory (at least `refs/` and `objects/`) lies on a mount of its own. git updates a ref
  through a lock file and a rename; an error from the rename reaches git synchronously, unlike an
  error on close. The server would see every commit, atomically, as one order, with plain git
  including `rebase` and `--amend` (*to be verified*).

There is no remote in 3a and 3b: the mount *is* the server. 3a and 3b are bound by the rule that
there is no `.git` inside the mount and leave the read-only export unchanged; 3c touches that
rule in a different way
([decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).

**Where the check happens.** On the server. In 3a and 3b when files are written through the
mount, as today; rules across several files are checked when the session is committed
(`i3cm session commit`), in 3b for instance from a git commit hook. In 3c when git updates a ref.

**Answer to the core question.** In 3a and 3b there is no push, so nothing carries intermediate
states to the server. What is in the working tree is already on the server and checked; a state
with open findings is valid (section 1). In 3c each commit is checked as it is made; a refused
commit fails the ref update.

**What is good** (*to be verified*). 3a and 3b build on an existing, checked path and need no new
state on the server and no separate git server; there is no git history on the server, so
redaction only concerns local repositories, as with an export. Access is that of the mount. 3a
extends commands that exist today. 3c combines plain git with a synchronous, atomic check per
commit and avoids the problems of `checkout` on the mount.

**What it costs** (*to be verified*).

- All variants need the mounted file system (`/dev/fuse`), which is not available everywhere, for
  instance in many containers, and the network.
- 3a: agents use a git-like tool, not git itself; it offers what the session commands offer.
- 3a, 3b: the server decides per file write, not per commit; a commit only groups writes, and
  writes across many files are not atomic.
- 3b: rejections are reported on close or `fsync`, and many programs, git among them, ignore
  errors there; which errors reach git and when is to be measured.
- 3b: `.gitignore` and `.gitattributes` in the mount would be files of the session; they belong
  in `info/exclude` and `info/attributes` under `GIT_DIR`.
- 3b: generated files and the canonical front matter appear in `git status`; `git add -A` hits
  paths the mount refuses. git notices changes by modification time and size; where the server
  writes canonical front matter, `git status` may have to hash every file again.
- 3b: orders of other agents appear as local changes; `git commit -a` takes them into the local
  history under one's own name.
- 3b: `checkout`, `reset`, `stash` and switching branches write many files: each an order, not
  atomic, some refused; switching a branch changes the live state for all members. git does not
  write a file in place but deletes it and creates it anew (*to be verified*): two orders per
  file, and in between the object does not exist. Creating it again revives the object only in
  the same folder with the same type; references to it can make the deletion fail. The mount
  supports writing in place, not saving through a new file and a rename.
- 3b: git history and versions are separate, and every agent has its own history.
- 3c: untried. Garbage collection, packs, `packed-refs` and the reflog over a mount; a poor error
  message on refusal ("cannot update ref"); how the server stores git objects; it touches the
  no-`.git`-in-the-mount rule in a different way.

**Open points.** Which git-like operations 3a offers beyond the session commands. Which git
commands are allowed in the mount (3b). Whether log and diff tools of the session can replace
local git. How a rejection is reported when `git checkout` writes 200 files. Whether 3c works at
all (experiment E7).

### 4.4 Approach 4: mixed forms

**Idea.** Combine a binding check with an earlier, optional one. Examples:

- *4a, pre-check plus push.* A git hook sends the index or the new state as an order with
  `"dry_run": true` ("would this be accepted?"); the push stays binding (approach 1). `pre-commit`
  runs on a commit but not on `rebase` or `cherry-pick`; a merge runs `pre-merge-commit`;
  `pre-push` gets the range of commits and can check each before the transfer. The
  `reference-transaction` hook (git 2.28 and later) runs on every ref update, so also on
  `--amend`, `rebase`, `cherry-pick` and `merge`, and can abort in its `prepared` phase (*to be
  verified*). Hooks are distributed through `core.hooksPath` or `init.templateDir`; both are
  client configuration that a clone cannot bring along.
- *4b, mounted working tree plus push into a server repository.* The mount checks writes, the
  push supplies the git history.
- *4c, approaches 1 and 3 side by side.* git for agents with network and without the mounted
  file system, the mount for everyone else; one mapping (section 3) for both.
- *4d, a hook that pushes after every commit*, on top of approach 1, so that git as usual gets a
  check per commit without a dedicated tool.

**Where the check happens.** Advisory on the client, binding on the server at push or write time.

**Answer to the core question.** Only as good as the binding part. The intermediate-state
question of approach 1 remains unless every commit is pushed.

**What is good** (*to be verified*). Early feedback without a required new tool; git works as
usual.

**What it costs** (*to be verified*). Two places to build and maintain. git does not install
hooks on clone, and `--no-verify` skips `pre-commit` and `pre-push`: the pre-check gives
feedback, not a guarantee. In 4b, agent A changes `x.md` through the mount while agent B pushes a
change to `x.md` on an old base commit; the push fails ("fetch first" or `version.changed`)
although B saw nothing of A in the git log until a generated commit appears. 4c doubles the
build. In 4d, if the server rejects, a local commit remains that the hook cannot take back;
behaviour without network is open.

**Open points.** Whether a mixed form carries the costs of both parts. Who sees which rejection.

## 5. Comparison

A neutral summary of sections 4.1 to 4.4, in three tables. It states properties, not weights.
Findings are possible in every approach: a state with findings is accepted and reported
(section 1). The row "states with write errors can reach the server" therefore concerns write
errors only. All entries are *to be verified*.

**Approach 1: the server speaks the git protocol**

| Criterion | 1a | 1b | 1b′ | 1c | 1c′ | 1d |
|---|---|---|---|---|---|---|
| where the check happens | push | push, final state only | push, dry run per intermediate tree | push | push | push to `refs/for/main` |
| states with write errors can reach the server | no | yes | no | no | no | no |
| states with findings reach the server | yes, reported | yes, reported | yes, reported | yes, reported | yes, reported | yes, reported |
| intermediate commits | none: one commit per push | kept, unchecked, without version | kept, checked, without version | each its own version | each its own version up to the first refusal | not kept; the server writes its own commit |
| partial acceptance | not applicable | no | no | no, all or nothing | yes, the ref moves to the last accepted commit | no |
| feedback to the agent | synchronous | synchronous | synchronous | synchronous | synchronous | synchronous |
| git history and versions | match | intermediate commits without version | intermediate commits without version | match | match | match; the local history differs |
| git history on the server, in the backup | yes, as a versioned object | yes | yes | yes | yes | yes |
| service account reading all sessions | yes | yes | yes | yes | yes | yes |
| works offline until the push | yes | yes | yes | yes | yes | yes |
| atomic over many files | yes | yes | yes | yes | per commit | yes |
| needs `/dev/fuse` | no | no | no | no | no | no |
| new state on the server | git repository object | git repository object | git repository object | git repository object | git repository object | git repository object |
| needs a transaction across orders in the kernel | no | no | no | yes | no | no |
| new kernel interfaces (section 6) | yes | yes | yes | yes | yes | yes |
| changes a rule of the session design (decision 0006) | yes | yes | yes | yes | yes | yes |
| on the client | plain git; squash or push per commit | plain git | plain git | plain git | plain git | plain git; `fetch` and `reset` after each push |
| receiving side on the server | `pre-receive` | `pre-receive` | `pre-receive` | replacement | replacement | `proc-receive` |
| noise in diff and status | low | low | low | low | low | low |
| redaction affects | server history | server history | server history | server history | server history | server history |

**Approaches 2 and 3: a tool on the client, or the mount**

| Criterion | 2a git-like tool | 2b remote helper | 3a tool on the mount | 3b plain git over the mount | 3c git directory on a mount |
|---|---|---|---|---|---|
| where the check happens | commit | push, per commit | write; session commit | write | commit (ref update) |
| states with write errors can reach the server | no | no | no | no | no |
| states with findings reach the server | yes, reported | yes, reported | yes, reported | yes, reported | yes, reported |
| intermediate commits | none: commit and push coincide | each its own version up to the first refusal | no git commits; states of the session | local only | each its own version |
| partial acceptance | not applicable | yes, `origin/main` on the last accepted commit | not applicable | not applicable | not applicable |
| feedback to the agent | synchronous | synchronous | synchronous, from the tool | error log of the mount | synchronous, terse ("cannot update ref") |
| git history and versions | match | match, if hashes are stable across clones | the session's own states | separate; each agent has its own history | match |
| git history on the server, in the backup | no | no | no | no | git objects on the mount, form open |
| service account reading all sessions | no | no | no | no | open |
| works offline | no | yes, until the push | no | no | no |
| atomic over many files | yes | per commit | no | no | per commit |
| needs `/dev/fuse` | no | no | yes | yes | yes |
| new state on the server | no | no | no | no | git objects and refs |
| needs a transaction across orders in the kernel | no | no | no | no | no |
| new kernel interfaces (section 6) | yes | yes | none known | none known | open |
| changes a rule of the session design (decision 0006) | yes | yes | no | no | touches it differently |
| on the client | the tool; covers all commands that create commits | the helper; plain git | the tool | plain git; all commands that write the tree hit the mount | plain git, including `rebase` and `--amend` |
| noise in diff and status | low | low | low | generated files, canonical front matter, changes of others | low |
| redaction affects | local repositories | local repositories | session versions only | local repositories | git objects on the mount |

**Approach 4: mixed forms**

| Criterion | 4a pre-check + push | 4b mount + push | 4c 1 and 3 side by side | 4d push after every commit |
|---|---|---|---|---|
| where the check happens | push; early on the client | write, and push | as 1 or as 3, per agent | push, after every commit |
| states with write errors can reach the server | as 1 | as 1 for the push part | as 1 or as 3 | no, if every commit is pushed |
| feedback to the agent | synchronous, early | error log of the mount, then the push | as 1 or as 3 | synchronous, after each commit |
| works offline | yes | no | per part | open |
| needs `/dev/fuse` | no | yes | for the mount part | no |
| new state on the server | git repository object | git repository object | git repository object | git repository object |
| needs a transaction across orders in the kernel | as 1 | as 1 | as 1 | no |
| changes a rule of the session design (decision 0006) | yes | yes | yes | yes |
| on the client | hooks to install; a clone does not bring them | mount and git | either | a hook to install |
| redaction affects | server history | server history | server history | server history |

## 6. What a decision needs

**Criteria**, unordered and to be weighed:

- Does the approach meet the premise (no state with a write error reaches the server)?
- How natural is it for agents, measured by errors and questions back?
- What does it mean for redaction, rights per reader and backup?
- What do building and running it cost: does it need a transaction across orders in the kernel,
  new kernel interfaces, a change to a rule of the session design, new state on the server, or a
  program on the client?

**Experiments:**

- **E1.** The same wiki task through (a) git with one commit per push, (b) git with any number of
  commits per push, (c) the mount with local git. Observed: commits per push, rejections, whether
  agents understand the messages, how often a push must first fetch generated or follow-up
  commits.
- **E2.** A working tree on the mount with `checkout`, `reset`, `stash`, `add -A` and branch
  switches: what works, what fails, what reaches the agent; whether git replaces files by delete
  and create; which errors reach git on `fsync` and close; how long `git status` takes when the
  server writes canonical front matter.
- **E3.** `git http-backend` with a `pre-receive` hook and dry runs: feasibility, failure modes,
  parallel pushes; the same for a replacement of the receiving side (1c′) and `proc-receive` (1d).
- **E4.** Session logs of existing agents: how often do they commit and push?
- **E5.** A prototype commit command as a thin wrapper; the list of git commands that create
  commits (`rebase`, `--amend`, `cherry-pick`, `merge`) and what the wrapper must intercept;
  compared with a `reference-transaction` hook and a remote helper.
- **E6.** A prototype remote helper (2b): `fetch` with generated commits, `push` as one order per
  commit, and how refusals and partial acceptance are reported back to git.
- **E7.** A git directory on a mount (3c): commit, `rebase`, `gc`, packs and `packed-refs`; what
  the agent sees when a ref update is refused.
- Mixed forms 4b and 4c need no experiment of their own; they follow from E1 to E3.

**Measurements:** time of a push or commit with 1, 100 and 20 000 files; time of clone and fetch
with generated commits over 1 000 and 100 000 orders; share of pushes with more than one commit.

**What the kernel might need**, depending on the approach (preliminary, not requested yet):

- the changes of a room, sorted by the tenant's sequence, with rights checked and with the
  account that made them (approaches 1, 2, 4);
- free metadata on an order (commit id, message), readable in the list of versions (1, 2; in 2b
  for hashes that are stable across clones);
- confirmation that a dry run passes all i3cm hooks of ordinary orders and the checks of the
  session (1b′, 4a);
- a transaction across orders, a chain with a version per step (only 1c).

## 7. Open points

### 7.1 The core question

Sections 1 and 4; recorded in [decision 0004](decisions/0004-where-integrity-is-checked.md).

### 7.2 The repository boundary

Probably one repository per session, to be weighed against one per room or one per view
([decision 0005](decisions/0005-one-repository-per-session.md)).

### 7.3 Redaction

History is never rewritten, in general
([decision 0003](decisions/0003-history-is-never-rewritten.md)); redaction is the case that
prompted the rule. Redaction is the only defined intervention into stored content: it purges
content and records a new backup entry, and it never rewrites git history. How redaction works on
the git path is open and belongs to the general
[discussion on redaction](https://github.com/orgs/i3cm-org/discussions/21) in i3cm. Ways seen so
far, all *to be verified*:

| Way | What stays stored | Hashes, tags, frozen states | Backup |
|---|---|---|---|
| (a) no git history on the server (approaches 2a, 2b, 3a, 3b) | old content in the agents' local repositories, as with an export | unchanged locally | not affected |
| (b) pointers instead of content: the tree carries `_id` and version, the bytes come through the API | only pointers in git | stable | pointers deliver redacted content after a restore |
| (c) shallow clones only | packs with old content on the server, not delivered; the purpose of redaction is missed there | stable | packs in the backup with old content |
| (d) no history before an anchor: the repository starts at a fixed state, older versions stay reachable only through the API | nothing before the anchor in git | stable from the anchor on | not affected before the anchor |
| (e) wait for the general discussion | depending on the form | depending on the form | depending on the form |

Way (b) costs a filter on the client and breaks `git diff` for such files.

### 7.4 Further open points

- **Rejected commits.** How a rejection is reported, and what the agent does next.
- **When the server stores a different form.** How the agent learns that the server shows a
  change differently from how it was sent. Options: refuse unless byte-identical (does not
  tolerate i3cm hooks that write); a follow-up commit on top that `git pull --ff-only` fetches.
  Rewriting the transferred commit is ruled out
  ([decision 0003](decisions/0003-history-is-never-rewritten.md)). On the mount (3a, 3b) the
  server's form always shows, as a local change in `git status`.
- **Non-fast-forward pushes.** Decided: wherever the server keeps git history, it refuses
  non-fast-forward pushes; force-push is excluded. Rewriting local history before a push
  (`commit --amend`, `rebase`, `reset --soft`) stays the client's business
  ([decision 0003](decisions/0003-history-is-never-rewritten.md)). Open: how each approach
  reports the refusal.
- **Branches, merge and reset.** Whether agents need branches, merges and a reset to an earlier
  state within a session, and how each approach would offer them.
- **Relation to the session export and the mount.** Whether the git path is an additional
  writing path next to the read-only export, replaces it, or is only the tool on top of the mount
  ([decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).
- **Commit point of the session.** Whether a push sets a commit point of the session, and whether
  it is accepted while findings are open.
- **Large folders.** How the approaches behave with many files and large parts; whether Git LFS,
  partial clone or sparse checkout help. git and i3cm hash content differently, so their hashes
  never match.
- **Type changes in one order.** Turning working files into objects of a module changes types in
  one order; on approach 1 this is a generated commit, on 2 and 3 it is open.
- **Existing sessions.** From when on history appears when a repository is created for a session
  that already exists.
