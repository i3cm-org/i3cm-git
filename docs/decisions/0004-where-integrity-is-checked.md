# 0004 — Where integrity is checked

- Status: open
- Date: 2026-12-07

## Context

i3cm checks every change on the server. An order (one atomic change) is either valid as a whole
and becomes a new version, or it is rejected. A git commit is made on the client, without the
server, but it is an intermediate state that the next push transfers to the server. A push
transfers all commits since the last common state, not only the last one.

Where and when the premise below is checked is the core question of the git path. The approaches
are described in full in the [concept, section 4](../concept.md#4-the-approaches) and compared in
[section 5](../concept.md#5-comparison).

## Premise

Every state that can reach the server must be valid in i3cm's terms. The maintainers have set
this requirement; it is not one of the options. The options differ in where and when it is
checked.

A state *reaches* the server when it becomes part of the server's stored history or live state;
objects held only while a push is being checked do not count (working definition, *to be
verified*).

Valid has two levels, because the kernel allows intermediate states with findings. A state with a
write error is invalid and is refused. A state with a finding (a rule across several files is
violated) is accepted today and the finding is reported.

How the premise is read is open:

- (a) Do options 1b′ (every intermediate state checked in a dry run, only the final state
  written) and 1d (intermediate commits do not reach the server's history) meet the premise?
- (b) Is a state with a finding valid, or only a state without findings?

The answers narrow the choice but do not make it.

## Options

The options are equals; the numbering and lettering are not a ranking.

1. **The server speaks the git protocol and checks on push.** Agents use plain git. Variants:
   - (1a) one commit per push, or pushing commit by commit (`git push origin <sha>:main` in a
     loop), so every state on the server is checked;
   - (1b) a whole push as one order. Option 1b does not meet the premise as described:
     intermediate commits reach the server's history unchecked, and marking them (for instance
     with git notes) does not keep a clone from checking them out. It stays listed for
     comparison, and in case a way is found to keep such commits out of the server's history;
   - (1b′) a cumulative dry run: each intermediate tree is checked as a difference from the base
     in a dry run, only the final state is written; checks that depend on the transition are not
     covered; whether it meets the premise is question (a);
   - (1c) a chain of orders in one transaction, each commit with a version of its own; it needs a
     transaction across orders, which the kernel does not have today;
   - (1c′) a chain without a common transaction: the ref moves to the last accepted commit;
   - (1d) a submission ref (`refs/for/main`): the server applies the final tree as one order and
     creates its own commit on `main`; the client fetches and resets afterwards; whether it meets
     the premise is question (a).
2. **A tool on the client translates git work into orders.** Variants: (2a) a git-like tool
   whose commit exists only once the server has accepted it; (2b) a remote helper
   `git-remote-i3cm` that turns `fetch` and `push` of plain git into orders and stops at the first
   refused commit (how git learns of a partly accepted push is *to be verified*).
3. **On top of the mounted file system.** Variants: (3a) a tool with git-like operations built on
   the session commands and the session's commit point; (3b) plain git over the mount with its
   git directory outside the mount; (3c) the mirror image, a local working tree with the git
   directory on a mount, so that every ref update is checked; `rebase` and a fast-forward
   `merge` bring several commits per ref update (*to be verified*).
4. **Mixed forms.** An advisory step plus a binding check, or two paths side by side: (4a) a
   pre-check through git hooks with a binding check on push; (4b) a mounted working tree plus a
   push; (4c) approaches 1 and 3 side by side; (4d) a hook that pushes after every commit, on top
   of approach 1 or 2b, advisory like 4a.

No option is chosen.

## Options ruled out

None have been dropped. Option 1b does not meet the premise as described and is kept for
comparison only (see option 1b). The premise is the measure for every option. That a transferred state is refused rather than changed silently is a working assumption of
the concept, not a decision.

## Consequences

Until this question is decided, the git path is described as a design with options, not as a
finished interface. The decision will weigh: whether the premise is met, how natural the
approach is for agents, what it means for redaction, rights per reader and backup, and what it
costs to build and run. The experiments that feed it are listed in the
[concept, section 6](../concept.md#6-what-a-decision-needs). The decided answer will be recorded
in a new record that supersedes this one.
