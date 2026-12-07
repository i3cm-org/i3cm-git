# 0005 — One repository per session

- Status: proposed
- Date: 2026-12-06

## Context

Every approach that builds a git tree from i3cm objects needs a repository boundary: which
objects belong to one repository. git knows no rights per path; everyone who can clone a
repository sees all of it. In i3cm, rights come from rooms and apply downwards; an object can lie in several rooms, and
subrooms can carry other rights. A session is a shared working folder with uniform profiles at
its root: all members see the same tree, and its files are kept byte for byte.

## Decision

1. Proposed: one git repository per session. Its tree is the session's tree (layout in the
   [concept, section 3.2](../concept.md#32-layout-of-a-repository)).
2. Objects outside the session, generated files and subscriptions are not part of the
   repository.
3. This is the likely answer, not a settled one; it is to be weighed against the alternatives
   below before it is accepted.

## Alternatives considered

- **One repository per room:** an object can lie in several rooms, and subrooms with other rights
  would cut the tree differently for each reader.
- **One repository per view:** paths in views are not stable, and an object with several types
  appears at several paths.
- **One repository per tenant** (a separate data space on an i3cm server, with its own objects
  and accounts): git cannot hide parts of a repository from a reader, so it would
  only work for readers who may see everything.

## Consequences

The uniform profiles of a session match git's model, where a repository is readable as a whole or
not at all. Access ([0002](0002-agents-token-as-password.md)) maps directly onto the session's
profiles. Work that spans several sessions spans several repositories. Objects that do not live
in a session are not reachable through git under this boundary. When a repository is created for a
session that already exists, it is open whether the repository starts with the session's
current state or also carries generated commits for the session's earlier versions.
