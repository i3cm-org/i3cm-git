# 0003 — History is never rewritten

- Status: accepted
- Date: 2026-12-07 (first recorded 2026-12-06 for redaction only)

## Context

In i3cm nothing is overwritten: every change creates a new version copy-on-write, and every state
can be traced and restored. git, on the other hand, allows rewriting history: amending, rebasing
and force-pushing commits that others have already fetched. Commit and tag hashes depend on the
whole history before them, so rewriting one commit changes every hash after it.

The case that prompted the rule is redaction. In git, the usual way to remove content from
history is to rewrite it. In i3cm, redaction is the only defined intervention into stored
content: it purges content and records a new backup entry. Its form is still under
[discussion](https://github.com/orgs/i3cm-org/discussions/21).

## Decision

1. History on the git path is never rewritten, in general and not only to redact. Nothing that
   has reached the server is overwritten.
2. Redaction is the only defined intervention: it purges content and records a new backup entry.
   It never rewrites commits, tags or refs. How redaction works on the git path belongs to the
   general discussion on redaction in i3cm; the ways seen so far are listed in the
   [concept, section 7.3](../concept.md#73-redaction).
3. Wherever the server keeps git history, it refuses non-fast-forward pushes; force-push is
   excluded. Rewriting local history before a push (`commit --amend`, `rebase`, `reset --soft`,
   `pull --rebase`) stays the client's business. Where a ref on the server moves with every commit
   (variant 3c), amending or rebasing commits already on `main` is such a non-fast-forward change
   and is refused.

## Alternatives considered

- **Rewrite history to redact, as git tools do:** every clone would diverge from the server,
  every hash after the redacted commit would change, and the guarantee that every state can be
  traced would no longer hold.
- **Apply the rule to redaction only and allow force-push otherwise:** a force-push would
  overwrite states that have reached the server, which contradicts copy-on-write.

## Consequences

Redaction needs its own answer: no git history on the server, pointers instead of content,
shallow clones only, or a form that follows from the general discussion. Until then, any approach that keeps git history on the server keeps old content
there. A difference between what was sent and what the server stores must come back as a
follow-up commit or a refusal, not as a rewritten commit
([concept, section 7.4](../concept.md#74-further-open-points)). An agent whose push is refused as
not fast-forward fetches and rebases or merges locally before it pushes again.
