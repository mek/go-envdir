# Agent Rules

This file defines how automated agents work in this repository.

## Scope

Applies to all files under this repository. The canonical authority for
governance is `SPEECHACT.md`. The canonical contribution process is
`CONTRIBUTING.md`.

## Build and Test

```
make check    # fmt-check, vet, test
make build    # build CLI and example binaries
make test     # go test ./...
make vet      # go vet ./...
```

Run `make check` before committing. All checks must pass.

## Style

- Standard library only. No new dependencies without discussion.
- `gofmt` clean. No exceptions.
- Comments state what code does, not how it feels. Concise and direct.
- Error messages are lowercase, no trailing punctuation.
- Exit code 111 for setup failures, matching daemontools convention.

## Documentation Freshness

Update documentation in the same commit as the change that affects it.
If a change does not affect documentation, say why in the commit message.

## Boundaries

- Do not modify files outside this repository.
- Do not push to `trunk` directly; use a branch and pull request.
- Do not weaken CI checks, tests, or security policies.
- Do not commit secrets, tokens, or credentials.

## Felicity Gate

Before any state-mutating operation (write, commit, push), verify:

1. **Standing:** The action is within the authorized scope.
2. **Validity:** The change matches existing interfaces and conventions.
3. **Blast radius:** The working tree is clean or changes are isolated; a rollback path exists.
4. **Attestation:** Protected contracts and irreversible actions have explicit sign-off.

If any precondition fails, stop and report to the human principal.
