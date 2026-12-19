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

## Realistic by default

Unless the owner asks for another style, make every image realistic, like a photograph,
however fantastical the idea. Seeing impossible ideas as if they were real is what the
owner enjoys most about making these images. So keep what makes the idea impossible, such
as its scale or its magic, clearly visible, and make that part look real too, rather than
turning the idea into an ordinary real-world scene.

## Anime style

Image generators' default anime look gives itself away at a glance. When a prompt asks
for an anime style, write the rendering out so it looks hand-drawn instead:

- **Ask for a hand-drawn look:** "a flat, graphic anime illustration that looks
  hand-drawn by a human digital artist, not rendered". Don't use "key visual", "polished",
  "highly detailed", "dramatic lighting" or "cinematic": they bring back the
  over-rendered look.
- **Line art:** crisp, with varied line weight, tinted to each area's colour rather than
  pure black.
- **Shading:** two or three flat cel tones per material with hard-edged shadow shapes. No
  airbrushed gradients, no glossy skin or highlights on skin, no detailed muscle shading.
- **Light:** one clear light source, named with its direction. All shadows share one
  tint (cool blue or violet). No bloom, lens flare, sun rays, rim lights or HDR look.
- **Colour:** a limited palette: one dominant hue across the whole picture, shadows
  tinted to match, and a single accent colour. A subtle grain over the whole image. The
  owner prefers this flat, muted look to a bright, clean, saturated one.
- **Where the detail goes:** crisp detail on the face, hands and designed objects (armour
  trim, sword fittings, ornaments). Skin, cloth and sky stay as large, simple areas.
  Backgrounds are simplified into clean graphic shapes with few tones, lower in contrast
  than the figure.
- **Hair and faces:** hair in a few large clumps with sharp highlight shapes and some
  stray strands, not thousands of fine strands. A small, simple nose and mouth; the
  detail goes into the eyes.
- **Composition:** avoid the centred, camera-facing "poster" pose. Prefer a diagonal or
  tilted composition, cropping by the frame edges, and motion that runs out of the
  picture.

## Feet

The owner doesn't want to see toes, in any image. Give characters closed footwear, such
as boots, closed shoes or fully wrapped feet, and say in the prompt that the toes are
covered; never sandals or bare feet. Or frame the picture so the feet are out of it.

## Reporting images

The owner works in VS Code. When you report images you made or imported, link each one
so that it opens with a click: a Markdown link whose text is the filename and whose target
is the image's path from the gallery root, with forward slashes, such as
`[ember-wyrm-v01.png](_incoming/images/ember-wyrm-v01.png)`. Link a waiting image in
`_incoming/images/` and an imported one in its `pics/`. An overview sheet in a temporary
folder outside the gallery gets a link with its full path.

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

### Publishing the site

The site is published with GitHub Pages from the `gh-pages` branch, at
https://cheshire0xff.github.io/image-gallery/. That branch holds only the export, and
`_site/` is a worktree of it, which `main` ignores. Publish only when the owner asks:

1. Run `git status`. The site should show what is committed on `main`: if anything in
   `gallery/` isn't committed, ask the owner whether to commit it first.
2. If `_site/` is missing, as in a fresh clone, add it back with
   `git fetch origin gh-pages` and `git worktree add _site gh-pages`.
3. Run `gallery export _site --palette graphite`. Never edit, add or remove files in
   `_site/` by hand.
4. Give the owner the export's summary. If it wrote or removed nothing, stop: there is
   nothing to publish.
5. Commit: `git -C _site add -A`, then `git -C _site commit -m "Publish <what changed>"`.
6. Push with `git -C _site push origin gh-pages` only once the owner says so. Pages updates
   the site a minute or two later.

Never force-push `gh-pages`, or rewrite its history, without the owner's go-ahead.
