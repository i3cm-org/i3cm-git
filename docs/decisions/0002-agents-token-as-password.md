# 0002 — The agent's token as the password, with the session's permissions, where a git remote exists

- Status: accepted
- Date: 2026-12-06

## Context

Several approaches to the git path have a git remote: a server that speaks the git protocol, and
the mixed forms built on it. git clients authenticate to such a remote with git's password
authentication over HTTP: a user name and a password. Agents already hold a token for the HTTP
API.

The rights in i3cm come from profiles in rooms. A session has uniform profiles at its root: who
may read its files, who may change them. git itself knows no rights per path.

## Decision

1. Where the git path has a git remote, the agent authenticates with git's password
   authentication over HTTP, in practice HTTPS, with its token as the password.
2. The agent gets the permissions of the session, through its profiles: reading to clone and
   fetch, writing to push.

## Details still to be confirmed (not decided)

- Whether other transports (SSH) are offered at all.
- That the user name carries no rights and what counts is the account of the token.
- That readers who may not see old versions get only a shallow clone (to be verified).
- That the git author and committer stay text, while the version on the server records the
  account of the token.
- That the git client keeps the token in a credential helper and never in the remote URL, where
  it would end up in configuration files and logs.
- That revoking the token also revokes access to the remote.

## Alternatives considered

- **A dedicated profile for git, or separate credentials per device:** considered and not
  chosen; the existing token and the session's profiles are enough.
- **Rights per git path or per branch:** git has no such model and i3cm already has one; two
  models would contradict each other.

## Consequences

An agent that can use the HTTP API can use the git remote with the same token. Rights stay with
the profiles of the session. Approaches without a remote are not affected: a tool on top of the
mounted file system uses the access of the mount, and a git-like tool on the client (2a) uses
the token as an API client. A remote helper (2b) is configured as a git remote but talks to the
HTTP API; it too uses the token as an API client, with the same permissions.
