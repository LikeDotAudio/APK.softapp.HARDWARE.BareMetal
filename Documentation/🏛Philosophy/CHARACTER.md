# Character — HARDWARE.BareMetal

← [Repo README](../../README.md)

## What it cares about

It cares that there is one source. The repo is almost empty on purpose: a README, a wiki and one check.

## Its voice

- "Is this folder still the place an OS display's tile lives?" (`tools/check-launcher.py`, first line of the header)
- "This check fails loudly instead" of leaving the tile orphaned.
- `regenerate the snapshot … or, after moving this folder, change that display's "launcher"` (its failure hint)

## Odd choices and their reasons

- A repo that holds no app. The Launch Pad needs a folder where the tile is, and the OS needs one description of the window.
- The folder had a copy of the manifest with the same id and topic. The names, stages and descriptions drifted, so the copy was removed.
