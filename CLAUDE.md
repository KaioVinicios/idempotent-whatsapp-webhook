# CLAUDE.md

## Documentation

This project follows the Voynan docs standard ([`docs/README.md`](docs/README.md)). Detailed rules load from `.claude/rules/` when working in `docs/` or in test files.

- A change that alters behavior updates the affected documents in `docs/` in the same change.
- Before reporting work as done, run `python tools/trace-check/trace_check.py --tests <test folders>` and fix every error.

## This repository

A solution to the challenge in [`CHALLENGE.md`](CHALLENGE.md); its scope and constraints are in [`docs/prds/PRD-001-idempotent-whatsapp-webhook.md`](docs/prds/PRD-001-idempotent-whatsapp-webhook.md). `CHALLENGE.md` is a translation of the original statement: never change what it says.

Before reporting work as done, also run `python -m pytest tools/trace-check/tests .claude/skills/author-stamp/tests` and `npx markdownlint-cli2`, as CI does.
