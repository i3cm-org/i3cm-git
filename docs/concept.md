# Concept: git as an access path

This page is the reference concept of `i3cm-git`. It describes the existing access paths, how
i3cm objects map onto git, the core question, the four approaches considered with their
variants, and what a decision between them needs. The approaches are presented as equals; the
numbering and lettering are for reference only and are not a ranking. Statements marked *to be
verified* are conclusions of the design work, or technical claims about git, that experiments
still have to confirm.

Terms used here: the **kernel** is the core of i3cm that provides objects, versions, rights and
the interfaces for people and agents; a **tenant** is a separate data space on an i3cm server with its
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
that does not block a write; `i3cm session commit` refuses while findings are open. An order may
name the versions it expects (`expectVersions`, or `If-Match`); if an object has changed in the
meantime, the order fails with `version.changed`. A change to frozen content fails with
`object.frozen`. A **dry run** (`"dry_run": true`) checks an order completely and rolls it back.

## 1. The core question

i3cm checks every change on the server. Objects have types and parts, they live in rooms that
carry permissions, and every change creates a new version copy-on-write; nothing is overwritten.
The server decides at the end of an order: either the whole change is valid and becomes a new
version, or it is rejected.

git works differently. A commit is made on the client, without the server, but it is an
intermediate state that the next push transfers to the server. A push transfers all commits since
the last common state, not only the last one. From this follows the premise. The maintainers
have set it; it is not one of the options:

> **Every state that can reach the server must be valid in i3cm's terms.**

A state *reaches* the server when it becomes part of the server's stored history or live state;
objects held only while a push is being checked do not count (working definition, *to be
verified*).

*Valid* has two levels, because the kernel allows intermediate states with findings:

- A state with a **write error** (for instance an unknown attribute, a changed frozen part, a
  refused name) is invalid. It must not reach the server; the change is refused.
- A state with a **finding** (a rule across several files is violated) is accepted today and the
  finding is reported; `i3cm session commit` refuses while findings are open. Whether such a
  state is valid in the sense of the premise, or only a state without findings, is open.

The premise is set; how it is read is open, and this is the preliminary question:

- (a) Do variants 1b′ (every intermediate state checked in a dry run, only the final state
  written) and 1d (intermediate commits are transferred but, by the working definition, do not
  reach the server's history) meet the premise?
- (b) Is a state with a finding (accepted, reported) valid, or only a state without findings?

The answers narrow the choice but do not make it. The core question is where and when the
premise is checked.

| Place | Who decides | Consequence |
|---|---|---|
| when a file is written | the server, through the mounted file system | every file is checked before a commit takes it up; rules across several files are reported as findings |
| when a commit is made | the server, called by a tool on the client (binding) or by a git hook (advisory) | binding only if the commit exists only once the server has accepted it |
| when a ref is updated | the server, through a mount under the git directory (3c), or a git hook on the client (4a, advisory) | the commit counts only once the ref reaches it |
| when a push arrives | the server, through the git protocol or a remote helper | the server checks every transferred commit, only the final state, or does not keep the intermediate commits |

A commit is made without the network. A conclusion of the design work, *to be verified*: a
binding check at the moment of the commit needs a connection to the server at that moment,
through the mounted file system or a tool on the client; a git hook checks only in an advisory
way, because it can be skipped and must be installed. The approaches handle the commit
differently:

| Handling of the commit | What it means | Variants |
|---|---|---|
| the commit given up as the point of the check | every file write is checked; the git commit means nothing to the server | 3a, 3b; the write side of 4b |
| commit = transfer, enforced | every commit goes to the server on its own before the next one counts | 1a, 2a; 3c per ref update (with `rebase` and a fast-forward `merge` several commits, then as approach 1) |
| commit checked on the server at push time | the server checks every transferred intermediate state on its own | 1b′, 1c, 1c′, 2b |
| commit as a local proposal | the server does not keep the transferred commits; `main` carries its own commit | 1d |
| premise not met as described (for comparison) | only the final state is checked; intermediate commits lie unchecked on the server | 1b |

4a puts an advisory check on the client in front of one of these forms. 4d pushes after every
commit, but only as an advisory step; binding stays a variant of approach 1 or 2b. 4c puts a
variant of approach 1 next to approach 3. Whether 1b′ and 1d meet the premise is reading question
(a).

## 2. The existing access paths

| Path | What it is | Where checks and integrity live |
|---|---|---|
| HTTP API | `POST /v1/orders` and its short forms | The order is the transaction: rights, i3cm hooks, final state, all or nothing. Concurrency through `expectVersions` or `If-Match`, otherwise `version.changed`. No transaction across orders. `"dry_run": true` checks everything and rolls back. |
| Mounted file system (FUSE) | the objects of a tenant as files and folders, in views by type | Every close of a written file is one order; files are checked on the last close and on a rename to the target. An error from the final release of a file does not reach the program, so often only `/.i3cm-errors` at the root of the mount shows it. Rules across several files are findings; `i3cm session commit` refuses while findings are open. |
| Command-line tools | `i3cm` tools that call the server directly | Every call is one order. `sed -i` over many files is one order: all or nothing. |

git is not one of these paths today. A session can be exported to git as a read-only mirror
from outside; inside the mount there is no `.git`, and `git init` there is an error; a two-way
synchronisation with git is not provided. Approaches 3a and 3b are bound by these rules; variant
3c touches them in a different way (*to be verified*); approaches 1, 2 and 4 would need them
changed in the kernel's session design (open,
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
| commit point of the session | the last call of `i3cm session commit` | no counterpart; open per approach (section 4) |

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
  .gitattributes       generated: "* -text" (byte fidelity; approaches 1, 2 and variant 3c)
  .gitignore           generated: transient names (approaches 1, 2 and variant 3c)
```

On the mount (variant 3b, and the working tree of 4b) these two files would be files of the session; there they belong in
`info/attributes` and `info/exclude` under the git directory.

`refs/heads/main` is the live state; frozen states become annotated tags, proposed in the form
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
| empty folder | git does not know it; folders appear with their first file and do not disappear with their last |
| deleted, then created again with the same name and type in the same folder | revives the object |
| second file with the same `_id` | new object, reported as a finding |
| rename | identity through `_id`, otherwise the path in the base commit |
| generated paths, paths under `/.i3cm-*`, transient names | refuse |
| comment in the front matter, unknown attribute, wrong value type | refuse as a write error |
| rules across several files | accept, report as a finding |
| valid front matter in a non-canonical form | accept; the server shows the canonical form |
| frozen content or part changed | refuse (`object.frozen`) |
| push that is not a fast-forward; force-push | refuse |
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
instance in a `pre-receive` hook; for 1c′ and 1d `proc-receive` or a receiving side of its own).
The server sees all commits of a push and can check them together or one by one; it never sees
commits that are not pushed.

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
- *1b′, cumulative dry run.* Like 1b, but each intermediate tree n is checked as a difference from
  the base to tree n in a dry run; only the final state is written as an order. Every
  intermediate commit is checked but has no version of its own. Limits: checks that depend on the
  transition, such as i3cm hooks and counters, see only base to n, not n−1 to n; the result holds
  for the moment of the check; n dry runs with a growing difference. Whether this meets the
  premise is reading question (a) (section 1).
- *1c, a chain of orders in one transaction.* Each commit becomes its own order with its own
  version, and the whole chain runs inside one transaction: all or nothing. It cannot be
  pre-checked with a dry run, because commit n depends on the state after commit n−1. It needs a
  transaction across orders, which the kernel does not have today.
- *1c′, a chain without a common transaction, partial acceptance.* Each commit is applied as an
  order of its own, one after the other. At the first refused commit the server stops; the ref
  moves to the last accepted commit and the push reports the refusal with its reason. After
  `fetch`, `origin/main` is an ancestor of the local branch; the agent fixes the commit and
  pushes the rest. It fits a kernel without transactions across orders. With a plain
  `pre-receive` hook a ref is accepted or refused as a whole, so this needs a replacement for the
  receiving side or `proc-receive` (*to be verified*).
- *1d, a submission ref.* The agent pushes to `refs/for/main` instead of `main` (the pattern of
  review servers; on the server through the `proc-receive` hook, git 2.29 and later, *to be
  verified*). The server applies the final tree as one order and creates its own commit on
  `main`; the transferred commits are not kept, so the server's history contains only checked
  states. The client must `fetch` and `reset` afterwards; that reset rewrites local history only
  and stays the client's business. By the working definition (section 1) the intermediate commits
  do not reach the server; whether this meets the premise is reading question (a).

**What is good** (*to be verified*). git unchanged, also offline until the push; no new tool on
the client. A rejection arrives synchronously as a git error message with text and exit code
(`remote: …`). A push is atomic over many files, like `sed -i` on the mount. Conflicts the git
way: if `main` has moved on, the client refuses ("fetch first"), then `git pull --rebase`; on the
server `expectVersions` per object from the base commit.

**What it costs** (*to be verified*). Problems show up at push time, not at commit time. Each
variant pays in its own way: 1a a new habit (squash or push commit by commit); 1b unchecked
intermediate states; 1b′ checks that do not cover transitions, and n dry runs per push; 1c a
transaction across orders in the kernel; 1c′ a replacement for the receiving side, and commits
accepted earlier stay when a later one fails; 1d a `fetch` and `reset` after every push and a
local history that differs from the server's. With 1a, if the server adds a follow-up commit
(section 7.4) or other paths write in between, `main` is ahead of the local state after a push,
and the next push needs `git pull --rebase` first; the loop above stops after the first
follow-up commit. The git history on the server is state and must live in a versioned repository
object holding refs and packs, otherwise it is missing from the backup. Generated commits for
orders from other paths need an account that may read the files and their old versions in every
session. No merge on the server. The server refuses non-fast-forward pushes
([decision 0003](decisions/0003-history-is-never-rewritten.md)).

**Open points.** The order that writes files, pack and ref is applied first; the ref on disk is
updated afterwards. If that update fails, the order stands anyway. So the versioned object would
have to be authoritative and the disk only a cache; parallel pushes then fail on
`expectVersions` ("fetch first"). How one operation writes with the agent's rights and at the
same time updates the repository object that holds the git state. When generated commits
appear, and races between them and a push. Whether existing git libraries offer a usable server
side. All *to be verified*.

### 4.2 Approach 2: a tool on the client translates git work into orders

**Idea.** Software on the client turns git work into orders of the HTTP API, with the agent's
token. The server needs no git. Two variants:

- *2a, a git-like tool on the client.* A tool where "commit" sends the change to the server as an
  order and only completes if the server accepts it. Locally there is an ordinary repository for
  `log`, `diff` and branches. Changes of others come in through a `pull` of the tool that creates
  commits locally from orders of other paths, with the agent's token.
- *2b, a remote helper `git-remote-i3cm`.* git itself stays unchanged; the remote has a URL of the
  form `i3cm::https://…`, and git hands `fetch` and `push` to the helper, which translates them
  into API orders. On fetch it creates commits locally from the versions on the server. On push
  it sends each commit as an order of its own, stops at the first refused commit and reports the
  refusal to git, like 1c′ but on the client. How the helper reports a partly accepted push to git
  is *to be verified*: git probably does not update the tracking ref when a push reports an
  error, so `origin/main` stands on the last accepted commit only after a `fetch`. The helper
  could just as well send only the final state (like 1b) or check cumulatively (like 1b′).

**Where the check happens.** On the server, through the HTTP API: in 2a at commit time, called by
the tool; in 2b at push time, per commit, called by the helper.

**Answer to the core question.** In 2a a commit exists only once the server has accepted it;
there is no unchecked state, and commit and push coincide. In 2b every transferred commit is
checked as its own order; a refused commit stops the push and never reaches the server.

**What is good** (*to be verified*). Every commit becomes one order, so git history and i3cm
versions match. Feedback is synchronous. The server needs no git and keeps no git history
outside the versions; no account that reads all sessions is needed, because commits are created
on the client with the agent's token, and there are no packs in the backup. Redaction only
concerns local repositories (section 7.3, way a). In 2b agents use plain git, including `rebase`
and `--amend` before the commit has been pushed, and work offline until they push.

**What it costs** (*to be verified*). A program to install on the client. In 2a agents work with
a git-like tool, not with git itself, and have to learn it; the tool must cover all git commands
that create commits (`commit`, `--amend`, `rebase`, `cherry-pick`, `merge`, `revert`, `pull`); a
`reference-transaction` hook could catch these even with plain git (4a); a commit needs the
network. In 2b commit hashes must be the same in every clone, either because the helper creates
commits deterministically from the versions, or because the commit id is stored with the order
(section 6); a push can be only partly applied, as in 1c′. In both, the local history is the only
git history; two clones see the same commits only if their creation is stable.

**Open points.** Which git commands 2a must cover. How 2b reports refusals and a partly accepted
push to git (experiment E6). How 2b keeps hashes stable across clones and helper versions.
Whether a commit of the tool (2a) or an accepted push (2b) also sets a commit point of the
session, and whether it is refused while findings are open.

### 4.3 Approach 3: on top of the mounted file system

**Idea.** The session is mounted, and the server checks what is written through the mount. A tool
on top of the mounted file system alone is a valid outcome. Three variants:

- *3a, a tool on top of the mounted file system with git-like operations.* It builds on the
  existing session commands (`i3cm session log`, `diff`, `commit`) and on the session's commit
  point: history, differences, frozen states and the return to an earlier state of the session,
  offered in a form agents know from git. The history is the versions on the server; there is no
  push and no intermediate state outside the server. The commit is `i3cm session commit`.
- *3b, plain git over the mount.* The git working tree is the mount of the session. The git
  directory lies outside the mount and is addressed only through `GIT_DIR` and `GIT_WORK_TREE`
  (not through `--separate-git-dir`, which puts a `.git` file into the working tree), so no `.git`
  appears in the mount. git serves locally for history, branches and diffs. What is in the
  working tree is already on the server and checked; the git commit means nothing to the server.
- *3c, the mirror image: the git directory on a mount (to be verified).* The working tree is
  local; the git directory (or at least `refs/` and `objects/`) lies on a mount of its own. git
  updates a ref through a lock file and a rename; the server checks the new state as one order
  when the rename reaches `refs/heads/main`. An error from the rename reaches git synchronously,
  unlike an error from the final release of a file. The check happens per ref update. An
  ordinary commit moves `main` by one commit; then every commit is one order, synchronous and with
  plain git. `rebase` and a fast-forward `merge` move `main` to the end once and bring several
  commits per ref update; there the core question arises as at push time (variants of approach
  1). `commit --amend` and `rebase` over commits that are already on `main` are not
  fast-forwards; the server refuses them
  ([decision 0003](decisions/0003-history-is-never-rewritten.md)). Commits on other branches or
  on a detached `HEAD` are not checked as long as they do not reach `main`; how the server treats
  refs of other branches is open (experiment E7).

There is no remote in 3a, 3b and 3c: the mount *is* the server. 3a and 3b are bound by the rule
that there is no `.git` inside the mount and leave the read-only export unchanged; 3c touches
that rule in a different way
([decision 0006](decisions/0006-relation-to-the-session-export-and-the-mount.md)).

**Where the check happens.** On the server. In 3a and 3b when files are written through the
mount, as today (on the last close and on a rename); rules across several files are checked when
the session is committed (`i3cm session commit`). In 3c when git updates the ref.

**Answer to the core question.** In 3a and 3b there is no push, so nothing carries intermediate
states to the server. What is in the working tree is already on the server and checked. In 3c
each ref update is checked as it is made; a refused one fails. In all three the question moves
to whether a state with open findings is valid: today it is accepted and the finding is
reported; whether it is valid is reading question (b) (section 1).

**What is good** (*to be verified*). Builds on an existing, checked path. 3a and 3b need no new
state on the server and no git history there; redaction concerns only local repositories in 3b,
as with an export, and no git at all in 3a. Access is that of the mount. 3a knows no noise in
`git status` and no `checkout` problems. 3c avoids the `checkout` problems of 3b, because the
working tree is local.

**What it costs** (*to be verified*).

- All variants need the mounted file system (`/dev/fuse`), which is not available everywhere, for
  instance in many containers, and the network.
- 3a: agents use a git-like tool, not git itself, and have to learn it; branches and merges are
  missing as long as the tool does not offer them. Atomic per call of the tool; writes through
  the mount are atomic per file.
- 3b, the error path: the sources disagree on when a file is sent and where a rejection is
  reported (on `flush`, `fsync` or `close` for some writes, otherwise only on the final release).
  Errors from the final release do not reach the program, only `/.i3cm-errors`. That git notices
  nothing is certain only for errors from the release; to be measured (experiment E2).
- 3b, `checkout`, `reset`, `stash` and switching branches: git does not write a file in place
  but deletes it and creates it anew (*to be verified*): two orders per file, and in between the
  object does not exist. Creating it again revives the object only in the same folder with the
  same type; references to it can make the deletion fail. The mount supports writing in place,
  not saving through a new file and a rename. Each file one order, not atomic, some refused;
  switching a branch changes the live state for all members.
- 3b, `git status`: git notices changes by modification time and size; where the server writes
  canonical front matter or the mount reports other times, `git status` hashes files again (to be
  measured).
- 3b, noise: generated files and the canonical front matter appear in `git status`; `git add -A`
  hits paths the mount refuses. Orders of other agents appear as local changes; `git commit -a`
  takes them into the local history under one's own name. `.gitignore` and `.gitattributes` in
  the mount would be files of the session; they belong in `info/exclude` and `info/attributes`
  under `GIT_DIR`. git history and versions are separate, and every agent has its own history.
- 3c: garbage collection, packs, `packed-refs` and the reflog over a mount; a poor error message
  on refusal ("cannot update ref"); the server must read and hold git objects and provide
  generated commits as objects; several commits per ref update with `rebase` and fast-forward
  (then as approach 1); it touches the no-`.git`-in-the-mount rule in a different way.
- 3c, changes of others (*to be verified*): if `main` moves on through another path or another
  agent, index and working tree do not follow. `git status` shows the change of the other in
  reverse, and the next commit takes it back, as a valid fast-forward (like a push into a
  checked-out branch). If the whole git directory lies on the mount, all agents share `HEAD` and
  the index.

**Open points.** Which git-like operations 3a offers beyond the session commands. Which git
commands are allowed in the mount (3b). Whether log and diff tools of the session can replace
local git. How a rejection is reported when `git checkout` writes 200 files (3b). Whether a git
commit hook in 3b calls `i3cm session commit` (it would not be binding). Whether 3c works at all,
and how it treats other branches, a detached `HEAD` and changes of others to `main` (experiment
E7); whether a ref update in 3c sets a commit point of the session.

### 4.4 Approach 4: mixed forms

**Idea.** Combine two parts: an advisory early check or transfer with a binding check (4a, 4d),
or two binding paths side by side (4b, 4c). Variants:

- *4a, pre-check plus push.* git hooks send states as an order with `"dry_run": true` ("would
  this be accepted?"); binding stays a variant of approach 1. `pre-commit` runs on a commit but
  not on `rebase` or `cherry-pick`; a merge runs `pre-merge-commit`; `pre-push` gets the range of
  commits and can check each before the transfer. The `reference-transaction` hook (git 2.28 and
  later) runs on every ref update, so also on `--amend`, `rebase`, `cherry-pick` and `merge`, and
  can abort in its `prepared` phase; it also runs on `fetch` and must be filtered to
  `refs/heads/` (*to be verified*). Hooks are distributed through `core.hooksPath` or
  `init.templateDir`; both are client configuration that a clone cannot bring along. All hooks
  can be skipped: `--no-verify` skips `pre-commit`, `pre-merge-commit` and `pre-push`;
  `reference-transaction` can be switched off in the configuration (whether `--no-verify` skips
  it is *to be verified*).
- *4b, mounted working tree plus push into a server repository.* The mount checks writes, the
  push supplies the git history. The write side is as 3b, the push as a variant of approach 1.
- *4c, approaches 1 and 3 side by side.* git for agents with network and without the mounted
  file system, the mount for everyone else; one mapping (section 3) for both.
- *4d, a `post-commit` hook that pushes after every commit*, on top of approach 1 or 2b, without
  a dedicated tool. The push per commit is an advisory step like the pre-check of 4a: the hook can
  be skipped, and after a refusal the next push carries two commits. One commit per push holds
  only as long as every push succeeds; binding is the variant of 1 or 2b.

**Where the check happens.** 4a and 4d: advisory on the client, binding on the server at push
time. 4b: on write through the mount, and at push time. 4c: per path.

**Answer to the core question.** That of the binding part: in 4a and 4d the chosen variant of 1
(4d also 2b); in 4b the variant of 1 for the push; in 4c that of 1 or 3, per path.

**What is good** (*to be verified*). 4a and 4d: early feedback without a required new tool; git
works as usual. 4b: checked writes through the mount plus a git history on the server. 4c: agents
without `/dev/fuse` and agents with the mount each have a path.

**What it costs** (*to be verified*). Two parts to build and maintain, and the costs of both. In
4a and 4d hooks must be installed and can be skipped: the pre-check, or the push per commit, gives
feedback, not a guarantee; the pre-check of 4a needs the network. In 4b, agent A changes `x.md`
through the mount while agent B pushes a change to `x.md` on an old base commit; the push fails
("fetch first" or `version.changed`) although B saw nothing of A in the git log until a generated
commit appears; the working tree has the costs of 3b. 4c doubles the build. In 4d, if the server
rejects, a local commit remains that the hook cannot take back; without network the push fails
and the commit stays local and unchecked until the next successful push.

**Open points.** Whether a mixed form carries the costs of both parts. Who sees which rejection.
Commit point of the session: as in the binding part.

## 5. Comparison

A neutral summary of sections 4.1 to 4.4, in three tables with the same rows. It states
properties, not weights. Write errors and findings as in section 1; whether a state with a
finding is valid is reading question (b). All entries are *to be verified*.

**Approach 1: the server speaks the git protocol**

| Criterion | 1a | 1b | 1b′ | 1c | 1c′ | 1d |
|---|---|---|---|---|---|---|
| where the check happens | push | push, final state only | push, every intermediate state in a dry run | push, every commit | push, every commit | push to `refs/for/main`, final state |
| handling of the commit (section 1) | transfer enforced | premise not met as described | checked on the server | checked on the server | checked on the server | local proposal |
| states with write errors reach the server | no | yes (intermediate commits) | no | no | no | no |
| states with open findings reach the server | possible | possible | possible | possible | possible | possible |
| intermediate commits | none | kept, unchecked | checked, without version | each its own version | each its own version up to the first refusal | not kept |
| partial acceptance | not applicable | no | no | no, all or nothing | yes | no |
| feedback to the agent | synchronous | synchronous | synchronous | synchronous | synchronous | synchronous |
| git history and versions | match | intermediate commits without version | intermediate commits without version | match | match | match on the server; the local history differs |
| git history on the server, in the backup | yes, as a versioned object | yes | yes | yes | yes | yes |
| service account reading all sessions | yes | yes | yes | yes | yes | yes |
| merge on the server | no | no | no | no | no | the server writes its own commit |
| works offline | yes, until the push | yes, until the push | yes, until the push | yes, until the push | yes, until the push | yes, until the push |
| atomic over many files | yes | yes | yes | yes, the whole chain | per commit | yes |
| needs `/dev/fuse` | no | no | no | no | no | no |
| new state on the server | git repository object | git repository object | git repository object | git repository object | git repository object | git repository object |
| receiving side on the server | `pre-receive` | `pre-receive` | `pre-receive` | `pre-receive` | replacement for `receive-pack` or `proc-receive` | `proc-receive` |
| needs a transaction across orders in the kernel | no | no | no | yes | no | no |
| new kernel interfaces (section 6) | yes | yes | yes | yes | yes | yes |
| changes a rule of the session design (decision 0006) | yes | yes | yes | yes | yes | yes |
| on the client | plain git; loop or squash | plain git | plain git | plain git | plain git; `fetch`, fix, push again | plain git; `fetch` and `reset` after each push |
| noise in diff and status | low | low | low | low | low | low |
| redaction affects | server history | server history | server history | server history | server history | server history |

**Approaches 2 and 3: a tool on the client, or the mount**

| Criterion | 2a git-like tool | 2b remote helper | 3a tool on the mount | 3b plain git over the mount | 3c git directory on a mount |
|---|---|---|---|---|---|
| where the check happens | commit | push, per commit | write; session commit | write | ref update |
| handling of the commit (section 1) | transfer enforced | checked on the server | given up | given up | transfer enforced, per ref update; with several commits as 1 |
| states with write errors reach the server | no | no | no | no | no with one commit per ref update; otherwise as 1 |
| states with open findings reach the server | possible | possible | possible; the session commit refuses | possible | possible |
| intermediate commits | each its own version; commit and push coincide | each its own version up to the first refusal | no git commits | local only | one order per ref update; with several commits as 1 |
| partial acceptance | not applicable | yes; `origin/main` only after `fetch` (*to be verified*) | not applicable | not applicable | not applicable |
| feedback to the agent | synchronous | synchronous | synchronous from the tool; on write `/.i3cm-errors` | `/.i3cm-errors`; some errors from `flush` or `close` | error from the rename, terse ("cannot update ref") |
| git history and versions | match | match, if hashes are stable across clones | the same | separate; each agent has its own history | match |
| git history on the server, in the backup | no | no | no | no | git objects on the mount, form open |
| service account reading all sessions | no | no | no | no | open |
| merge on the server | no | no | not applicable | not applicable | no |
| works offline | no | yes, until the push | no | no | no |
| atomic over many files | yes | per commit | per call of the tool; on write per file | no | per ref update |
| needs `/dev/fuse` | no | no | yes | yes | yes |
| new state on the server | no | no | no | no | git objects and refs |
| receiving side on the server | the API | the API | the mount and the tool | the mount | the mount, rename of the ref |
| needs a transaction across orders in the kernel | no | no | no | no | open |
| new kernel interfaces (section 6) | yes | yes | none known | none known | yes |
| changes a rule of the session design (decision 0006) | yes | yes | no | no | touches it differently |
| on the client | the tool, for all commands that create commits | the helper; plain git | the tool, git-like commands, no git | plain git; a list of allowed commands | plain git; `--amend` and `rebase` on `main` refused |
| noise in diff and status | low | low | not applicable | generated files, canonical front matter, changes of others | changes of others appear in reverse |
| redaction affects | local repositories | local repositories | session versions only, as today | local repositories | the git directory on the server |

**Approach 4: mixed forms**

| Criterion | 4a pre-check + push | 4b mount + push | 4c 1 and 3 side by side | 4d push after every commit |
|---|---|---|---|---|
| where the check happens | early on the client (hooks); binding as the variant of 1 | write (mount), and push | per path, as 1 or 3 | push after every commit (hook); binding as 1 or 2b |
| handling of the commit (section 1) | as the variant of 1 | given up (write) and as 1 (push) | per path | as 1 or 2b; push per commit only as an advisory step |
| states with write errors reach the server | as 1 | no on write; as 1 for the push | per path | as 1 or 2b |
| states with open findings reach the server | possible | possible | possible | possible |
| intermediate commits | as 1 | as 1 | per path | one per push, as long as every push succeeds |
| partial acceptance | as 1 | as 1 | per path | as 1 or 2b |
| feedback to the agent | synchronous, early | `/.i3cm-errors`, then the push | per path | synchronous after the commit; the local commit stays |
| git history and versions | as 1 | versions through the mount between pushes | per path | as 1 or 2b |
| git history on the server, in the backup | as 1 | yes | yes (path 1) | as 1 or 2b |
| service account reading all sessions | yes | yes | yes | as 1 or 2b |
| merge on the server | no | no | no | no |
| works offline | yes; the pre-check needs the network | no | per path | no; the commit stays local and unchecked |
| atomic over many files | yes | no on write, yes on push | per path | yes |
| needs `/dev/fuse` | no | yes | for path 3 | no |
| new state on the server | git repository object | git repository object | git repository object | as 1 or 2b |
| receiving side on the server | as 1 | the mount, and as 1 | per path | as 1, or the API (2b) |
| needs a transaction across orders in the kernel | as 1 | as 1 | as 1 | as 1 or 2b |
| new kernel interfaces (section 6) | yes | yes | yes | yes |
| changes a rule of the session design (decision 0006) | yes | yes | yes (path 1) | yes |
| on the client | hooks through `core.hooksPath` or `init.templateDir`; can be skipped | plain git | per path | a `post-commit` hook; can be skipped |
| noise in diff and status | low | as 3b | per path | low |
| redaction affects | server history | server history | server history and local repositories | as 1 or 2b |

## 6. What a decision needs

**Criteria**, unordered and to be weighed:

- Does the approach meet the premise (no state with a write error reaches the server; 1b′, 1d and
  open findings depending on how the premise is read, section 1)?
- How natural is it for agents, measured by errors and questions back?
- What does it mean for redaction, rights per reader and backup?
- What do building and running it cost: does it need a transaction across orders in the kernel,
  new kernel interfaces, a change to a rule of the session design, new state on the server, or a
  program on the client?

**Experiments:**

- **E1.** The same wiki task through (a) git with one commit per push, (b) git with any number of
  commits per push, (c) the mount with local git. Observed: commits per push, rejections, whether
  agents understand the messages; for (a) also how often a follow-up commit or an order of
  someone else forces a `git pull --rebase` before the next push.
- **E2.** A working tree on the mount (3b) with `checkout`, `reset`, `stash`, `add -A` and branch
  switches: what works, what fails, what reaches the agent. Also: which system calls git uses to
  write the working tree (`unlink`, `O_EXCL`, `rename`); what happens to the object and to
  references to it between deletion and creation; at which point (`flush`, `fsync`, `close`,
  release) an error reaches git; whether `git status` hashes again after orders of others or
  canonical front matter.
- **E3.** `git http-backend` with a `pre-receive` hook and dry runs: feasibility, failure modes,
  parallel pushes; also `proc-receive` for 1c′ (partial acceptance) and 1d (submission ref).
- **E4.** Session logs of existing agents: how often do they commit and push?
- **E5.** A prototype commit command as a thin wrapper (2a); the list of git commands that create
  commits (`rebase`, `--amend`, `cherry-pick`, `merge`) and what the wrapper must intercept;
  compared with a `reference-transaction` hook (4a).
- **E6.** A prototype remote helper (2b): `fetch` with generated commits, `push` as one order per
  commit; how refusals and partial acceptance reach git (whether git leaves the tracking ref
  unchanged on a reported error and only `fetch` moves it); whether commit hashes stay the same
  across two clones; whether a follow-up commit appears on `fetch` when the server shows a change
  differently from how it was sent.
- **E7.** A git directory on a mount (3c): whether git tolerates refs, loose objects, packs,
  `packed-refs`, the reflog and garbage collection over the mount; what git reports on an error
  from the rename; what `rebase` and a fast-forward `merge` (several commits per ref update), refs
  of other branches and a detached `HEAD` do; what `git status` and the next commit show when
  another path moves `main` on; whether a shared git directory shares `HEAD` and the index among
  all agents.
- Mixed forms 4b and 4c need no experiment of their own; they follow from E1 to E3. 4a and 4d
  follow from E3, E5 and E6.

**Measurements:** time of a push or commit with 1, 100 and 20 000 files; time of `git status`
over the mount with 20 000 files, also after forced rehashing; time of clone and fetch with
generated commits over 1 000 and 100 000 orders; share of pushes with more than one commit; time
of 1b′ with n intermediate states.

**What the kernel might need**, depending on the approach (preliminary, not requested yet):

- the changes of a room, sorted by the tenant's sequence, with rights checked and with the
  account that made them and the account that triggered them (approaches 1, 2a, 2b, 3c and 4);
- free metadata on an order (commit id, message), readable in the list of versions (1, 2a, 2b; in
  2b for hashes that are stable across clones);
- confirmation that a dry run passes all i3cm hooks of ordinary orders and the checks of the
  session (1b′, 4a);
- a transaction across orders, a chain with a version per step (only 1c).

## 7. Open points

### 7.1 The core question

Sections 1 and 4, together with how the premise is read (section 1, questions a and b); recorded
in [decision 0004](decisions/0004-where-integrity-is-checked.md).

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
| (a) no git history on the server (2a, 2b, 3a, 3b) | old content in the agents' local repositories, as with an export; no git at all in 3a | unchanged locally | not affected |
| (b) pointers instead of content: the tree carries `_id` and version, the bytes come through the API | only pointers in git | stable | a restore applies redactions, so pointers then deliver redacted content |
| (c) shallow clones only | packs with old content on the server, not delivered; the purpose of redaction is missed there | stable | packs in the backup with old content |
| (d) wait for the general discussion | depending on the form | depending on the form | depending on the form |

Way (b) costs a filter on the client and breaks `git diff` for such files. Variant 3c and
approaches 1 and 4 fall under (b) to (d), because a git directory lies on the server. "No history
before an anchor" (the repository starts at a fixed state) is not a way of its own: it helps only
for content older than the anchor; a redaction after it would need a new anchor, that is a new
history, which comes close to rewriting. It belongs to the question of existing sessions
(section 7.4).

### 7.4 Further open points

- **Rejected commits.** How a rejection is reported, and what the agent does next.
- **When the server stores a different form.** How the agent learns that the server shows a
  change differently from how it was sent. Options: refuse unless byte-identical (does not
  tolerate i3cm hooks that write); a follow-up commit on top that `git pull --ff-only` fetches.
  Rewriting the transferred commit is ruled out
  ([decision 0003](decisions/0003-history-is-never-rewritten.md)). On the mount (3b) the
  server's form always shows, as a local change in `git status`; in 3a there is no difference.
  In 2a and 2b there is no git history on the server; if the server changes the content, history
  and versions match only if the tool or helper creates a follow-up commit locally on the next
  `fetch` (*to be verified*, experiment E6).
- **Non-fast-forward pushes.** Decided: wherever the server keeps git history, it refuses
  non-fast-forward pushes; force-push is excluded. Rewriting local history before a push
  (`commit --amend`, `rebase`, `reset --soft`, `pull --rebase`) stays the client's business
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
