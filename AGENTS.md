# strawberry

Guidance for AI agents and human contributors. This file is the single source
of truth for project conventions; `CLAUDE.md` only imports it.

## Project

A [Gleam](https://gleam.run) package targeting Erlang.

- `src/`: package source, entry point `src/strawberry.gleam`
- `test/`: gleeunit tests; test function names end in `_test`
- `.github/workflows/test.yml`: CI, including the Erlang and Gleam versions used

## Commands

```sh
gleam deps download                # Install dependencies
gleam run                          # Run the project
gleam test                         # Run the tests
gleam format src test              # Format the code
gleam format --check src test      # Check formatting, as CI does
```

CI runs the tests and the format check on every pull request, so both should
pass before you open one.

## Conventions

To be decided.
