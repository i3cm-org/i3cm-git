# 0003 — History is never rewritten, not even to redact

- Status: accepted
- Date: 2026-12-06

## Context

In i3cm nothing is overwritten: every change creates a new version, and every state can be traced
and restored. git, on the other hand, allows rewriting history: amending, rebasing and
force-pushing commits that others have already fetched. Commit and tag hashes depend on the whole
history before them, so rewriting one commit changes every hash after it.

Redaction is the one case in i3cm where content of old versions is changed in place: the
redacted versions are then frozen. In git, the usual way to remove content from history is to
rewrite it.

## Decision

1. History that has reached the server is never rewritten.
2. This holds for redaction too. Redaction on the git path does not rewrite commits, tags or
   refs.
3. How redaction works on the git path instead is open. It belongs to the general discussion on
   redaction in i3cm; the ways seen so far are listed in the
   [concept, section 7.3](../concept.md#73-redaction).

## Alternatives considered

- **Rewrite history to redact, as git tools do:** every clone would diverge from the server,
  every hash after the redacted commit would change, and the guarantee that every state can be
  traced would no longer hold.
- **Allow force-push for some accounts:** the same effect as rewriting, only less visible.

## Consequences

History may not be rewritten. As a consequence, a server with a git remote refuses
non-fast-forward pushes to the live state; the form this takes on each approach is open. When the
server stores a change in a different form than it was sent, whether the difference comes back as
a follow-up commit or the push is refused is open ([concept, section 7.4](../concept.md#74-further-open-points)).
Redaction needs its own answer: no git history on the server, pointers instead of content, shallow
clones only, or a form that follows from the general discussion. Until then, any approach that
keeps git history on the server keeps old content there.
