# i3cm-git

Due to limitations in my Claude plan, this repo contains only spec and decisions, implementation will be delivered soon.

**i3cm brings agentic work to systems of record.** AI agents are fast, flexible and productive. Business software has to be traceable, true to its data and reliable. i3cm joins the two. Every change is a transaction and creates a new version, nothing is overwritten, and every state can be traced and restored. That makes it safe to let agents work directly on the data a business depends on. The same base scales from one person's knowledge store to replacing an ERP.

**Agents work the way they already do.** Today's agents are at home with Unix tools and file systems: `ls`, `cat`, `grep`, `find`, editors and pipes. i3cm meets them there instead of inventing a protocol of their own. The data appears as a file system, and Unix tools read and write it, with the same rights and the same versioning as the API. Agents need no adapter and no training on a new interface, so they work at full speed; our current tests confirm this.

**From notes to an application — if you want one.** Agents like to work in plain Markdown files: notes, decisions, task lists. In i3cm such a working folder is data from the first line — every file is an object with a type and a history — and it can stay that way: flexible, changed by agents and people as the work requires. When a way of working has proven itself, it can be turned into an application with rights, checks and a user interface, while the files remain the same objects. An existing wiki is brought in with one tool, and a mere pile of documents is first turned into such a wiki the way agents already do well.

**Quickstart.** One command starts i3cm on your machine: `podman run --rm -it -v $XDG_RUNTIME_DIR/podman/podman.sock:/run/podman.sock ghcr.io/i3cm-org/i3cm-start:<version> up single`. Details, Docker, macOS and Windows, and the start prompts for agents are in [i3cm-start](https://github.com/i3cm-org/i3cm-start) ([start prompts](https://github.com/i3cm-org/i3cm-start/tree/main/prompts)).

**Under heavy development.** i3cm is young and moves fast. Interfaces, data formats and module contracts are not stable yet, and by design they will change until 1.0. Pin exact versions and expect breaking changes.

**Built with agentic software engineering.** Agents write most of the code, tests and documentation. People set the direction, make the decisions and are responsible for the result. Agents built on other models than the one that wrote a change review it, and every design decision is recorded.

**Free as a base, open for business.** We believe that base software like this should be free: it opens up many possibilities and leaves users in control of their own systems. That is why i3cm is open source under Apache-2.0. We invite everyone to contribute general-purpose modules as open source too, and we also want specialised software on top of i3cm to be offered under commercial licenses. Apache-2.0 allows both, and its explicit patent grant protects everyone who uses or contributes to i3cm.

**Contributions welcome.** Ideas, questions, bug reports and code are all welcome. Topics where help is especially wanted are collected in the [Discussions](https://github.com/i3cm-org/i3cm-base/discussions). The [documentation](https://github.com/i3cm-org/i3cm-base/tree/main/docs) explains the concepts.

**This repository** is `i3cm-git`, the git access path of [i3cm](https://github.com/i3cm-org/i3cm-base): agents work with i3cm objects through git. Modules bring the business functions, such as tasks, documents and mail. The kernel provides objects, versions, rights and the interfaces for people and agents.

## Overview

`i3cm-git` is a fourth access path to i3cm, next to the HTTP API, the mounted file system (FUSE)
and the command-line tools that call the server directly. Agents already know git well: clone,
edit, commit, push, log, diff. `i3cm-git` lets them use that knowledge on i3cm objects. In the
approaches with a git repository, objects, their types, parts and versions appear as a git tree;
in every approach the rights still come from the rooms and
profiles of i3cm, and every change still becomes a new version on the server.

The git path is independent of the other paths. It may end up as a server that speaks the git
protocol, as a git-like tool or a remote helper on the client, as a tool on top of the mounted
file system, or as a mixed form; each of these is a valid outcome.

### The core question

i3cm checks every change on the server: an order (one atomic change) is either valid as a whole
and becomes a new version, or it is rejected. A git commit, however, is made on the client without
the server, and it is an intermediate state that the next push transfers to the server. In i3cm's
terms every state that can reach the server must therefore be valid, not only the last one of a
push. That premise is set; how it is read, and where and when it is checked, is the open
question this repository works on. Four approaches, with variants, are described as equals;
none is preferred.

## Documentation

The reference documentation is in [docs/](docs/README.md):

- [docs/concept.md](docs/concept.md): the terms used, the three existing access paths, how i3cm
  objects map onto git, the core question, the four approaches with their variants and what a
  decision needs.
- [docs/decisions/](docs/decisions/README.md): the design decisions, decided and open.

The core question was first put up for comments in
[Discussion #41](https://github.com/orgs/i3cm-org/discussions/41); redaction, which the git path
depends on, is discussed in [Discussion #21](https://github.com/orgs/i3cm-org/discussions/21).
Comments are welcome there and in the
[Discussions](https://github.com/i3cm-org/i3cm-base/discussions).

## License

Apache-2.0, see [LICENSE](LICENSE).
