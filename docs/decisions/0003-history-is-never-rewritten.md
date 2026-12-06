# 0003 — History is never rewritten to redact

- Status: accepted
- Date: 2026-12-06

## Context

In i3cm nothing is overwritten: every change creates a new version, and every state can be traced
and restored. git, on the other hand, allows rewriting history: amending, rebasing and
force-pushing commits that others have already fetched. Commit and tag hashes depend on the whole
history before them, so rewriting one commit changes every hash after it.

As things stand today, redaction in i3cm changes the content of old versions in place and then
freezes them; redaction itself is still under discussion. In git, the usual way to remove content
from history is to rewrite it.

## Decision

1. History on the git path is never rewritten to redact. Redaction does not rewrite commits, tags
   or refs.
2. How redaction works on the git path instead is open. It belongs to the general discussion on
   redaction in i3cm; the ways seen so far are listed in the
   [concept, section 7.3](../concept.md#73-redaction).
3. Open as well: whether the rule applies to history in general, and thus whether the server
   refuses non-fast-forward pushes and rewritten commits altogether.

## Alternatives considered

- **Rewrite history to redact, as git tools do:** every clone would diverge from the server,
  every hash after the redacted commit would change, and the guarantee that every state can be
  traced would no longer hold.

## Consequences

Redaction needs its own answer: no git history on the server, pointers instead of content,
shallow clones only, no history before an anchor, or a form that follows from the general
discussion. Until then, any approach that keeps git history on the server keeps old content
there. If the rule is extended to history in general, a server with a git remote refuses
non-fast-forward pushes to the live state, and a difference between what was sent and what the
server stores must come back as a follow-up commit or a refusal, not as a rewritten commit
([concept, section 7.4](../concept.md#74-further-open-points)).
