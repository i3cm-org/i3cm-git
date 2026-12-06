# Documentation

`i3cm-git` is the git access path of i3cm. Agents work with i3cm objects through git: in the
approaches with a git repository, an object and its parts appear as files in a git tree; a change
goes back to the server and becomes a new version there. The path stands next to the three
existing ones (the HTTP API, the mounted file system and the command-line tools) and is
independent of them. Rights come from the rooms and profiles of i3cm as on every other path; git
itself knows no rights per path.

## The core question

i3cm checks every change on the server. An order (an atomic change, in API terms) is either valid
as a whole and becomes a new version, or it is rejected; nothing is overwritten. A git commit is
made on the client, without the server, but it is an intermediate state that the next push
transfers to the server. The premise, stated by the maintainers: every state that can reach the
server must be valid in i3cm's terms, not only the last one of a push.

Where and when that is checked is the open core question. Four approaches are described as
equals, in the same structure, without a recommendation:

1. The server speaks the git protocol and checks on push.
2. A git-like tool on the client checks each commit with the server.
3. A tool on top of the mounted file system; every write is checked as today.
4. Mixed forms: an optional early check plus a binding one.

## Where to start

| You want to | Read |
|---|---|
| Understand the access path, the mapping onto git and the four approaches | [concept.md](concept.md) |
| Compare the approaches side by side | [concept.md, comparison](concept.md#5-comparison) |
| See what a decision needs: criteria and experiments | [concept.md, what a decision needs](concept.md#6-what-a-decision-needs) |
| Know what is decided and why | [decisions/](decisions/README.md) |
| Comment on the core question | the [Discussions](https://github.com/i3cm-org/i3cm-base/discussions) of i3cm |

## What is decided

| Topic | State | Record |
|---|---|---|
| The git path is independent of the other access paths; a tool on top of the mounted file system alone is a valid outcome | accepted | [0001](decisions/0001-git-is-an-independent-access-path.md) |
| Where a git remote exists: the agent's token as the password over HTTPS, with the permissions of the session's profiles | accepted | [0002](decisions/0002-agents-token-as-password.md) |
| History is never rewritten to redact | accepted | [0003](decisions/0003-history-is-never-rewritten.md) |

## What is open

| Topic | State | Record |
|---|---|---|
| Where integrity is checked: on push, on commit, on write, or a mixed form | open | [0004](decisions/0004-where-integrity-is-checked.md) |
| One repository per session | proposed | [0005](decisions/0005-one-repository-per-session.md) |
| How redaction works without rewriting history; whether the rule applies to history in general (non-fast-forward pushes) | open | [0003](decisions/0003-history-is-never-rewritten.md), [concept.md](concept.md#73-redaction) |
| How a rejected commit is reported and what the agent does next | open | [concept.md](concept.md#7-open-points) |
| What the agent sees when the server stores a change in a different form than it was sent | open | [concept.md](concept.md#7-open-points) |
| How the approaches behave with many files and large parts | open | [concept.md](concept.md#7-open-points) |
| Branches, merge and reset to an earlier state within a session | open | [concept.md](concept.md#74-further-open-points) |
| Relation to the read-only session export and the no-`.git`-in-the-mount rule | open | [0006](decisions/0006-relation-to-the-session-export-and-the-mount.md) |

Until the core question is decided, the pages describe the design and its options, not a
finished interface.
