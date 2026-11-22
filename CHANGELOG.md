# Changelog

## 0.1.0 - 2026-11-18

- picomatch 4.0.7 with one change: repeated extglobs `+(...)` and `*(...)` throw `TypeError` with code `E_PICOMATCH_GUARD_REPEATED_EXTGLOB`.
- `scripts/vendor.mjs` copies the package into a repo with a `.source` stamp and fails the build if the copy differs.
- Derivative of picomatch (MIT); not affiliated with it.
