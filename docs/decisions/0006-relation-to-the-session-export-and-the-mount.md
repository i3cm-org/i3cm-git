# 0006 — Relation to the session export and the mount

- Status: open
- Date: 2026-12-06

## Context

Today git touches a session in two ways only. A session can be exported to git as a read-only
mirror from outside. Inside the mounted file system there is no `.git`; `git init` there is an
error. A two-way synchronisation with git is not provided.

A git path that writes would change this picture. How it relates to the export and to the
no-`.git`-in-the-mount rule depends on the approach chosen for the core question
([0004](0004-where-integrity-is-checked.md)): approach 3 (a tool on top of the mounted file
system) is bound by the rule and keeps its git directory outside the mount; approaches 1, 2 and 4
would need a change of the export and no-two-way rule in the kernel's session design.

## Options

The options are equals; the lettering is not a ranking.

- **(a) An additional writing path from outside.** The git path writes from outside the mount;
  the read-only export stays as it is, next to it.
- **(b) The git path replaces the export.** The repository of the git path is also the way to
  read a session's history in git; the separate export goes away.
- **(c) Only the tool on top of the mounted file system** (approach 3). It is bound by the
  no-`.git`-in-the-mount rule; the export and the no-two-way rule stay unchanged.

No option is chosen. A planned WebDAV access may raise the same question; it is not part of this
record.

## Alternatives considered

The options above are the alternatives. Allowing a `.git` inside the mount is not among them,
because it contradicts the current rule for every approach.

## Consequences

Options (a) and (b) require a change to the kernel's session design (export, no two-way
synchronisation) and are tied to approaches 1, 2 or 4. Option (c) requires no such change and
ties the decision on the core question to approach 3. The answer follows from, or constrains,
[0004](0004-where-integrity-is-checked.md); the two are decided together.
