# Everforest for Orca

[Everforest](https://github.com/sainnhe/everforest) via a dark forest-path painting: surfaces are the
image's own olive greens (`#181c11`, `#1a2412`, `#202e15`, `#263d18`), text is the warm sunlit cream
(`#ded3a3`), and the accents are the leaves (`#94b83f`), moss (`#7fae6a`), sun gold (`#cdb87a`),
earth amber (`#c08a4a`) and the rare reddish leaf (`#c25a4a`). No blue in the surfaces.

Covers the interface tokens and the editor's code colors. The terminal palette is separate
(Settings → Terminal).

## Develop

```sh
orca plugin validate .
orca plugin install .
orca plugin dev watch .    # loads this folder into Orca and prints its logs and reloads; Ctrl-C unloads it
```

Orca names the publisher after where the plugin is installed from: the GitHub or GitLab owner of
its repository, or `local` for a folder. See
https://github.com/stablyai/orca/blob/main/docs/reference/plugin-authoring.md.

## Palette

Sampled from the forest-path image: k-means clusters gave the surface greens, the sunlit gap gave the
cream text, the leaf highlights and moss the accents. Every syntax color keeps ≥3:1 contrast on
`#181c11`, so Orca does not drop any of them.
