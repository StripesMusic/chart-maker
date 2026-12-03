# Design

A printed drum chart. The writing screens are ink on white. Performance mode is the same chart in white on black.

- Type: Atkinson Hyperlegible Next, one family, self-hosted in `fonts/`.
- Bars are ruled lines. Repeats use repeat signs. Fills are hatched.
- Color marks sections only: filled section labels in the editor, a thick underline in the song list, and the count and current bar on stage.
- Corners are square or 3px. No gradients or decorative shadows.
- Performance is designed for phones first. The editor is designed for desktop first.
- Theme values live in the `PRINTED CHART` block at the end of the styles in `index.html`. The older rules above it are overridden there.
