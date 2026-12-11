# Component library

Every piece of this project's interface ruri has on file: the user's own
name for it, its handle, and its files. When the user names something
here, this is what they mean — go straight to its files rather than
searching for their words. Before building interface, look here first
and reuse what exists: `ruri search <words>` finds one, `ruri show <slug>`
reads it with its code and its pictures, `ruri add <slug>` copies it into
place, `ruri help` says the rest.

ruri maintains this file. Don't edit it by hand; it is rewritten whenever
the library changes.

## positioning-board — the positioning board
Standalone HTML board: drag/resize/snap/restack real images on the real canvas size, Lock in downloads <name>.layout.json; fill the LAYOUT block at the top.
Its files: templates/position.html
Tags: tool, layout, drag, glass panel
