# i3cm-git

A fourth way for agents to work with i3cm objects: through git.

i3cm keeps versioned objects with copy-on-write, types, parts and rooms. Agents already know git
well. This project explores how i3cm objects map onto git (trees, blobs, commits, refs) and where
the integrity of a change is checked: when it is pushed, or when it is committed.

Status: concept. Nothing to build yet.

License: Apache-2.0
