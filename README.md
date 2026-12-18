# Image gallery

Original images of whatever ideas come along, with no fixed theme. Some show revealing
outfits, on adults only; none are explicit.

Every image is made with AI. Next to each image is its prompt file (`.prompt.md`), which
says what was asked for, what the prompt added, the prompt itself, and which models wrote
the prompt and made the image.

## Layout

```text
gallery/<collection>/<subject>/pics/   the images and their prompts
gallery/<collection>/description.md    what a world or theme is (optional)
_rejected/                             images that didn't make it, with why
```

A collection is a world or a theme; a subject is one idea or thing in it, such as a
character, a place or a scene.

## License

Everything in this repository, the images and their prompt files included, is dedicated
to the public domain under [CC0 1.0](LICENSE). You can use it for anything, without asking
or giving credit.

## How it's made

The gallery is kept with the `gallery` plugin of
[cheshire-skills](https://github.com/cheshire0xff/cheshire-skills), which prepares the
prompts, makes the images and shows them in a local viewer. Images are stored as AVIF, in
Git LFS. A website for browsing them is planned.
