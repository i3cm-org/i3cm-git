# 0006 — Relation to the session export and the mount

- Status: open
- Date: 2026-12-07

## Context

Today git touches a session in two ways only. A session can be exported to git as a read-only
mirror from outside. Inside the mounted file system there is no `.git`; `git init` there is an
error. A two-way synchronisation with git is not provided.

A git path that writes would change this picture. How it relates to the export, to the rule that
there is no `.git` inside the mount, and to the rule that there is no two-way synchronisation
depends on the approach chosen for the core question
([0004](0004-where-integrity-is-checked.md)):

- The tool on top of the mounted file system (3a) and plain git over the mount with the git
  directory outside it (3b) are bound by these rules and keep them.
- A git directory on a mount of its own (3c) touches the no-`.git`-in-the-mount rule in a
  different way (*to be verified*).
- A server that speaks the git protocol (approach 1), a tool or remote helper on the client
  (approach 2) and the mixed forms (approach 4) would need the rules on export and two-way
  synchronisation changed in the kernel's session design.

## Options

The options are equals; the lettering is not a ranking.

- **(a) An additional writing path from outside.** The git path writes from outside the mount;
  the read-only export stays as it is, next to it.
- **(b) The git path replaces the export** (approaches with a server-side repository). The repository of the git path is also the way to
  read a session's history in git; the separate export goes away.
- **(c) Only the tool on top of the mounted file system** (3a or 3b). It is bound by the
  no-`.git`-in-the-mount rule; the export and the rule on two-way synchronisation stay unchanged.

Mixed forms that combine the mount with a push (4b, 4c) fall under (a) or (b) for their push
part. No option is chosen. A planned WebDAV access may raise the same question; it is not part of
this record.

## Options ruled out

- **A `.git` inside the session's mount:** it contradicts the current rule for every approach.

## Consequences

Options (a) and (b) require a change to the kernel's session design (export, no two-way
synchronisation) and are tied to approaches 1, 2 or 4. Option (c) requires no such change and
ties the decision on the core question to approach 3. Where variant 3c belongs depends on how its
git directory is stored and is to be verified. The answer follows from, or constrains,
[0004](0004-where-integrity-is-checked.md); the two are decided together.
