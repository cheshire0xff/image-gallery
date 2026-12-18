# Notes for agents

This is the owner's image gallery, kept with the `gallery` skill and command from
cheshire-skills. Follow the skill; this file adds the owner's own rules for this gallery.

## Everything here is public

The repository is public on GitHub and everything in it is CC0 (see `LICENSE`). The site
published from it will be public too. So whatever goes in is published:

- every kept image and its prompt sidecar, the Idea and the Notes included;
- every rejected image in `_rejected/`, with its prompt and the reason it was rejected:
  they stay in the repository, although the site never shows them;
- the descriptions of collections and subjects.

Write all of it for strangers to read.

## What may go in

- **Original work only.** No characters, logos, names or places from existing works, no
  real people, and no prompts "in the style of" a living artist. Original anime-style
  characters are fine.
- **Adults only for anything revealing,** as the skill's rules for the `skimpy` keyword
  say. Revealing, never explicit: no nudity and nothing sexual. GitHub's rules apply to the
  repository and its site.
- **Nothing local.** Reference pictures are paths inside the gallery. Notes give an
  original image's filename, never its path, and no sidecar names a folder on this PC or
  anything personal.

If a request would break one of these, say so and ask the owner instead of going ahead.

## Storage

- `gallery.toml` stores imported and rejected PNGs as AVIF at quality 80, and the commands
  keep each PNG in `_originals/`, which Git ignores. Never convert, re-encode or replace an
  image yourself.
- Images are in Git LFS (`.gitattributes`). Don't change which files LFS takes: an image
  committed without it stays in the public history for good.
- `_originals/` isn't backed up anywhere yet, so its PNGs exist only on this PC. Never
  delete or move them.

## Git and publishing

- Commit only when the owner asks, and push only with the owner's OK.
- Publishing the site isn't set up yet. Until it is, don't publish anything: tell the
  owner that `gallery view` shows the gallery locally.
