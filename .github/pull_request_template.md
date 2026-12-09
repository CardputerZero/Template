## What

<!-- One or two sentences. State the change and the module or feature it touches. -->

## Why

<!-- The problem, request, or device behaviour this addresses. Link an issue if there is one. -->

## How it was verified

- [ ] `cmake --preset linux-x86-64` and `cmake --build --preset linux-x86-64-dbg` pass locally
- [ ] Desktop simulator launched, and the touched screens / input paths were exercised
- [ ] `git clang-format --diff origin/main -- .` is clean for the changed lines

## Review checklist

- [ ] Diff stays scoped: no reformatting, reordering, or renaming of untouched code
- [ ] No commented-out debugging output, dead code, or leftover `TODO` markers
- [ ] Documentation updated when file paths, options, or behaviour change (`README.md`, `wiki/`)
- [ ] Hardware-related changes state board revision, bus/pin/connector, and whether they are device-only
- [ ] New public API in `src/platform/` or `src/viewmodel/` follows the existing naming and lifecycle conventions

## Screenshots

<!-- UI changes only: drag a before/after image, or point at a file under screenshot/. -->

## Notes for reviewers

<!-- Known limitations, follow-up work, or anything that needs a decision. -->
