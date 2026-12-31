# Address tag indicator — test evidence

- Upstream issue: https://github.com/openstreetmap/iD/issues/13506
- Base: `f70423b3aae8e70af9f7a18e215ac8aa2fc7eb57`
- Patch: `4418425045fef96b19a8f2fbe1da696f06be30f3`
- Six targeted regression tests: five failures on unmodified implementation, all six pass with patch.
- Full Vitest suite: 140 files passed, 4 skipped; 2325 tests passed, 9 skipped, 6 todo.
- JavaScript, CSS, data builds, ESLint and TypeScript type check completed successfully.
- Chromium: verified rendered indicators for both tag keys, clearing the input, selecting locality, and tag-change events.

## Screenshots

Before:

![Before](before.png)

After:

![After](after.png)

The screenshots use the actual address component and project styles in an isolated browser fixture with synthetic local data, not a deployed map editor. No real OSM data was edited. Other browsers were not tested.

## Logs

- [Baseline regression run](baseline.log)
- [Full patched test suite](tests.log)
- [Browser interaction](chromium.log)
- [JavaScript build](build-js.log)
- [ESLint](lint.log)
- [TypeScript](typecheck.log)
