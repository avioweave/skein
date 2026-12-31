# AvioWeave Skein

<img src="icon.svg" width="72" height="72" alt="icon" align="right">


See the `project-naming` convention:
this name passed a quick collision check but hasn't been signed off.

AvioWeave Skein: a browser IDE for Shuttle scripts, with syntax highlighting and easy git save.

Part of the [AvioWeave](https://github.com/avioweave) family. Tracked issues:
[avioweave/avioweave#14](https://github.com/avioweave/avioweave/issues/14).

## Vision
Second Life only let you script in-world: no local files, no unit tests, hard-to-trace
compile errors. Skein is the opposite — a real code editor (syntax highlighting for Shuttle),
real local files, and a straightforward way to save/commit into a git repo instead of being
stuck copying code in and out of a text box.

## Status

No editor code exists yet (`src/` is empty). Shuttle, the language Skein is meant to edit,
is still settling its own syntax and permissions/capability model — building a highlighter
or save flow against a grammar that's likely to change isn't useful yet. The live
[GitHub Pages demo](https://avioweave.github.io/skein/) is an honest placeholder explaining
this and linking to [avioweave/shuttle](https://github.com/avioweave/shuttle)'s design docs
and [avioweave/avioweave#14](https://github.com/avioweave/avioweave/issues/14), not a fake
editor mockup. It'll be replaced with a real demo once Shuttle's design is confirmed.
