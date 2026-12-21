# Changelog

## 0.1.0

- First release: usage and implementation counts above declarations in Kotlin and TypeScript, with
  optional JavaScript and Java.
- Counts above the declaration or inline at the end of its line (`usagesLens.position`).
- Click a count to see the usages or implementations in a peek window.
- Counts load only for what is on screen, are cached until something changes, and retry while the
  Kotlin language server is still indexing.
- Settings for languages, kinds, implementations, overrides, zero counts and wording.
- Offers once to turn off VS Code's built-in TypeScript reference counts, to avoid two lines.
