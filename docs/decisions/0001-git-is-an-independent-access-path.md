# 0001 — git is an independent access path

- Status: accepted
- Date: 2026-12-06

## Context

i3cm has three access paths: the HTTP API, the mounted file system (FUSE) and the command-line
tools that call the server directly. Each of them turns a change into orders, so rights and
checks apply as always. Agents also know git very well, and git brings history, diffs and
branches that the other paths do not offer in the same form.

A git path could be built as a layer over one of the existing paths, or as a path of its own.
Tying it to one path in advance would also decide the core question of where integrity is checked
(see [0004](0004-where-integrity-is-checked.md)) before it has been discussed.

## Decision

1. git is an access path of its own: it is decided on its own merits, and it is not a feature
   that one of the other paths (the HTTP API, the mounted file system, the command-line tools)
   has to provide. None of the other paths depends on it.
2. Independent does not mean built without the other paths. Its shape is not fixed by this
   decision: a server that speaks the git protocol, a git-like tool or a remote helper on the
   client that calls the server, a tool on top of the mounted file system, or a mixed form are all
   valid outcomes. A
   tool on top of the mounted file system alone would be a complete answer.

## Alternatives considered

- **git as a feature of the mounted file system only:** would rule out agents in environments
  without `/dev/fuse` and would decide the core question in advance.
- **git as a client of the HTTP API only:** would rule out a server that speaks the git protocol
  and would also decide the core question in advance.
- **No git path; agents use the mount and mirror it into git themselves:** keeps today's state,
  where git only mirrors a session read-only from outside; changes made in git do not reach the
  server.

## Consequences

The approaches can be compared on their merits, and an outcome that reuses the mounted file system
is not a fallback but an equal option. The mapping of objects onto git (concept, section 3) has
to be defined once for every approach that builds a git tree. Whichever approach is chosen
carries its own costs; nothing is gained for free from the other paths.
