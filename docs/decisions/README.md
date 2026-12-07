# Design decisions

Decisions that shape `i3cm-git`, based on MADR (Markdown Architectural Decision Records) and
extended by the status `open` and two optional sections, **Premise** and **Details still to be
confirmed**. Each record states its context, the decision, the alternatives considered and the
consequences. Once settled, a record is superseded by a later decision rather than rewritten, and
the old record points to its successor. Until the first release, a record may be corrected in
substance, with the date of the change noted. Decisions of the i3cm kernel are not repeated here.

Status `accepted` means settled. `proposed` means the likely answer, not yet settled. `open`
means the question is recorded with its options and no option is chosen; such a record lists
**Options** instead of a decision and **Options ruled out** instead of alternatives considered,
and is replaced by a decided record once the question is settled.

The background to all records is the [concept](../concept.md). New records start from
[the template](0000-template.md).

| Record | Decision | Status |
|---|---|---|
| [0001](0001-git-is-an-independent-access-path.md) | git is an access path of its own, independent of the HTTP API, the mounted file system and the command-line tools | accepted |
| [0002](0002-agents-token-as-password.md) | Where a git remote exists, the agent's token is the password (git's password authentication over HTTP, in practice HTTPS), with the permissions of the session's profiles | accepted |
| [0003](0003-history-is-never-rewritten.md) | History is never rewritten; the server refuses non-fast-forward pushes; redaction purges content and never rewrites git history | accepted |
| [0004](0004-where-integrity-is-checked.md) | Where integrity is checked: on push, on commit, on write, or a mixed form; the premise that every state that can reach the server must be valid is set, how it is read is open | open |
| [0005](0005-one-repository-per-session.md) | One repository per session | proposed |
| [0006](0006-relation-to-the-session-export-and-the-mount.md) | Relation to the read-only session export and the mount: additional writing path, replacement, or only the tool on top of the mount | open |
