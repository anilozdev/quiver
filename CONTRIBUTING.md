# Contributing to Quiver

Thanks for helping improve Quiver. Bug reports, small fixes, new Parquet/Arrow
features, benchmarks and documentation are all welcome.

## Setup

Quiver targets Blood 0.0.25. Install the Blood release for your platform, then
fetch the pinned dependencies and verify the package:

```sh
blood pkg fetch
blood check
blood test
```

The same three commands run in CI on every push and pull request.

## Writing changes

- Keep public API names, comments, docs and commit messages in English.
- Add or update tests in `parquet/*_tests.blood` for behavior changes.
- Cross-check reader/writer changes against pyarrow where practical; fixture
  generation snippets live in `testdata/README.md`.
- Run `blood check` and `blood test` before opening a pull request. `blood lint`
  reports advisories and warnings; avoid introducing new ones in production
  files.
- Update `BENCHMARKS.md` when a change meaningfully affects performance.

## Reporting issues

Include the Blood version, the Quiver commit, a minimal file or code snippet,
and the expected vs. actual result. For interoperability issues, note the
writer (Quiver, pyarrow, another implementation) and the Parquet page version,
encoding and compression used.
