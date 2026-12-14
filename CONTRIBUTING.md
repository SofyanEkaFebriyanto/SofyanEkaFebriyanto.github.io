# Contributing to Sofyanekafebriyanto.Github.Io

Thanks for considering a contribution! This is a small, mostly solo-maintained
project, so clear, focused pull requests help a lot.

## Ground rules

- Be kind and constructive — see our [Code of Conduct](CODE_OF_CONDUCT.md).
- Keep changes focused: one PR, one concern.
- Match the existing style of the surrounding code.

## Development setup

Static site — no build step. Open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Before opening a PR

1. Run whatever tests/build the project has (`CSS`: check for a test command
   in the manifest — `npm test`, `go test ./...`, `php artisan test`, or
   `pytest` as applicable) and make sure they pass.
2. Update the README/docs if you changed behavior or commands.
3. Describe *why* in the PR description, and link the related issue if there is one.

## Reporting bugs

Use the bug-report issue template and include steps to reproduce plus the
environment you ran. Security vulnerabilities should NOT be public issues —
see [SECURITY.md](SECURITY.md).

## Questions

Start a thread in [GitHub Discussions](https://github.com/SofyanEkaFebriyanto/SofyanEkaFebriyanto.github.io/discussions)
instead of opening an issue.
