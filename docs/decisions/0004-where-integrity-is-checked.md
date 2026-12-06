# 0004 — Where integrity is checked

- Status: open
- Date: 2026-12-06

## Context

i3cm checks every change on the server. An order is either valid as a whole and becomes a new
version, or it is rejected. A git commit is made on the client, without the server, but it is an
intermediate state that the next push transfers to the server. A push transfers all commits since
the last common state, not only the last one. In i3cm's terms every state that can reach the
server must therefore be valid.

Where and when that is checked is the core question of the git path. A binding check at commit
time needs either the mounted file system or a tool on the client; a check at push time needs the
server. The approaches are described in full in the [concept, section 4](../concept.md#4-the-approaches)
and compared in [section 5](../concept.md#5-comparison).

## Premise

Every state that can reach the server must be valid in i3cm's terms. This is the maintainers'
stated requirement, not one of the options; the options differ only in where and when it is
checked.

## Options

The options are equals; the numbering is not a ranking.

1. **The server speaks the git protocol and checks on push.** Agents use plain git. Variants:
   (a) one commit per push, so every state on the server is checked; (b) a push as one order, so
   intermediate commits reach the server unchecked; (c) each commit as its own order with a version of
   its own, in a chain inside one transaction, which needs a change to the kernel.
2. **A git-like tool on the client checks each commit.** A commit exists only once the server has
   accepted it; commit and push coincide.
3. **A tool on top of the mounted file system.** Every write is checked as today; there is no
   push and no intermediate state on the way to the server.
4. **Mixed forms.** An optional early check plus a binding one: a pre-check on commit with a
   binding check on push, a mounted working tree plus a push, approaches 1 and 3 side by side, or
   a hook that pushes after every commit.

No option is chosen.

## Alternatives considered

The options above are the alternatives. The criterion is the core requirement: every state that
can reach the server is valid. Option 1b meets it only if intermediate commits are kept out of
the server's history or marked. That a transferred state is refused rather than changed silently
is a working assumption of the concept, not a decision.

## Consequences

Until this question is decided, the git path is described as a design with options, not as a
finished interface. The decision will weigh: whether the core requirement is met, how natural the
approach is for agents, what it means for redaction, rights per reader and backup, and what it
costs to build and run. The experiments that feed it are listed in the
[concept, section 6](../concept.md#6-what-a-decision-needs). The decided answer will be recorded
in a new record that supersedes this one.
