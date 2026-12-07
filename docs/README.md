# Documentation

`i3cm-git` is the git access path of i3cm. Agents work with i3cm objects through git: in the
approaches with a git repository, an object and its parts appear as files in a git tree; a change
goes back to the server and becomes a new version there. The path stands next to the three
existing ones (the HTTP API, the mounted file system and the command-line tools) and is
independent of them. Rights come from the rooms and profiles of i3cm as on every other path; git
itself knows no rights per path.

## The core question

i3cm checks every change on the server. An order (one atomic change, in API terms) is either
valid as a whole and becomes a new version, or it is rejected; nothing is overwritten. A git
commit is made on the client, without the server, but it is an intermediate state that the next
push transfers to the server. The premise, set by the maintainers: every state that can reach
the server must be valid in i3cm's terms, not only the last one of a push. A state with a write
error is refused; a state with a finding (a rule across several files is violated) is accepted
today and the finding is reported. How the premise is read is open: whether variants that check
every intermediate state without keeping it as a version, or that do not keep intermediate
commits at all, meet it; and whether a state with a finding is valid.

Where and when that is checked is the open core question. Four approaches, with variants, are
described as equals, in the same structure, without a recommendation:

1. The server speaks the git protocol and checks on push (variants 1a, 1b, 1b′, 1c, 1c′, 1d).
2. A tool on the client translates git work into orders: a git-like tool (2a) or a remote helper
   for plain git (2b).
3. On top of the mounted file system, where every write is checked as today: a tool with
   git-like operations (3a), plain git over the mount (3b), or the git directory on a mount (3c).
4. Mixed forms: an advisory step plus a binding check, or two paths side by side (4a to 4d).

The core question was first put up for comments in
[Discussion #41](https://github.com/orgs/i3cm-org/discussions/41); where it and these pages
differ, these pages are the current state. The terms used (order, version, room, profile,
session, kernel, finding) are explained at the start of the [concept](concept.md).

## Where to start

| You want to | Read |
|---|---|
| Understand the access path, the mapping onto git and the four approaches | [concept.md](concept.md) |
| Compare the approaches side by side | [concept.md, comparison](concept.md#5-comparison) |
| See what a decision needs: criteria and experiments | [concept.md, what a decision needs](concept.md#6-what-a-decision-needs) |
| Know what is decided and why | [decisions/](decisions/README.md) |
| Comment on the core question | [Discussion #41](https://github.com/orgs/i3cm-org/discussions/41) and the [Discussions](https://github.com/i3cm-org/i3cm-base/discussions) of i3cm |

## What is decided

| Topic | State | Record |
|---|---|---|
| The git path is independent of the other access paths; a tool on top of the mounted file system alone is a valid outcome | accepted | [0001](decisions/0001-git-is-an-independent-access-path.md) |
| Where a git remote exists: the agent's token as the password (git's password authentication over HTTP, in practice HTTPS), with the permissions of the session's profiles | accepted | [0002](decisions/0002-agents-token-as-password.md) |
| History is never rewritten, in general; redaction purges content and never rewrites git history; the server refuses non-fast-forward pushes, local rewriting before a push stays the client's business | accepted | [0003](decisions/0003-history-is-never-rewritten.md) |
| Premise: every state that can reach the server must be valid in i3cm's terms | accepted | [0004, premise](decisions/0004-where-integrity-is-checked.md#premise) |

## What is open

| Topic | State | Record |
|---|---|---|
| Where integrity is checked: on push, on commit, on write, or a mixed form | open | [0004](decisions/0004-where-integrity-is-checked.md) |
| How the premise is read: which variants meet it, and whether a state with a finding is valid | open | [0004, premise](decisions/0004-where-integrity-is-checked.md#premise) |
| One repository per session | proposed | [0005](decisions/0005-one-repository-per-session.md) |
| How redaction works on the git path | open | [concept.md](concept.md#73-redaction), [Discussion #21](https://github.com/orgs/i3cm-org/discussions/21) |
| How a rejected commit is reported and what the agent does next | open | [concept.md](concept.md#74-further-open-points) |
| What the agent sees when the server stores a change in a different form than it was sent | open | [concept.md](concept.md#74-further-open-points) |
| How the approaches behave with many files and large parts | open | [concept.md](concept.md#74-further-open-points) |
| Branches, merge and reset to an earlier state within a session | open | [concept.md](concept.md#74-further-open-points) |
| Relation to the read-only session export and the no-`.git`-in-the-mount rule | open | [0006](decisions/0006-relation-to-the-session-export-and-the-mount.md) |

Until the core question is decided, the pages describe the design and its options, not a
finished interface.
