# Changelog

## 0.1.1

- TypeScript and JavaScript: functions written as constants (`export const Page = () => ...`, also in `memo` or
  `forwardRef`) now get their counts, like other functions.
- No more "no usages" on nameless callbacks (`useEffect(() => ...)`) or on values inside those functions.

## 0.1.0

- First release: usage and implementation counts above declarations in Kotlin and TypeScript, with
  optional JavaScript and Java.
- Counts inline at the end of the declaration's line by default, or above it (`usagesLens.position`).
- Click a count to see the usages or implementations in a peek window.
- Counts load only for what is on screen, are cached until something changes, and retry while the
  Kotlin language server is still indexing.
- Settings for languages, kinds, implementations, overrides, zero counts and wording.
- Offers once to turn off VS Code's built-in TypeScript reference counts, to avoid two lines.
