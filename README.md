# Idempotent WhatsApp webhook

A solution to Analu's "Idempotent WhatsApp webhook with a queue" challenge, for the Software Engineer Intern role. The service receives patient messages from a WhatsApp provider through a webhook, processes each one exactly once and replies without duplicates, even when the provider resends webhooks and fails part of the replies.

The full statement, translated into English, is in [CHALLENGE.md](CHALLENGE.md).

## How to run

Not available yet: the system is not implemented. When it is, `docker compose up` will start everything ([NFR-005](docs/requirements/non-functional.md#nfr-005--the-whole-system-starts-with-one-command)).

## Documentation

Scope, constraints, requirements, decisions and stories live in [`docs/`](docs/README.md), which follows the Voynan docs standard. Start with [docs/guides/onboarding.md](docs/guides/onboarding.md).

## Checks

The documentation checks that CI runs in [`.github/workflows/docs.yml`](.github/workflows/docs.yml):

```sh
pip install -r tools/trace-check/requirements.txt pytest
python -m pytest tools/trace-check/tests .claude/skills/author-stamp/tests
python tools/trace-check/trace_check.py
npx markdownlint-cli2
```

CI also checks the links inside the repository with [lychee](https://github.com/lycheeverse/lychee) and renders every Mermaid diagram.

They need Python 3.10+ and Node.js. Claude Code also needs `python3` on the path: a hook in [`.claude/settings.json`](.claude/settings.json) stamps every AI change in `docs/` with the session, the author from `git config` and the time.
