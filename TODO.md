# TODO

## Improvements

- Tighten `cmd/envdir` error output assertions.
  `TestRunReadError` currently checks only that stderr is non-empty.
  It should verify a stable, useful substring instead.
