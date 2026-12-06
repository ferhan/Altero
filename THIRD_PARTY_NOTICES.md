# Third-party notices

Altero is copyright Full Context Labs and licensed under the MIT License (see `LICENSE`). Altero is built on the following MIT-licensed project.

## claude-swap

Upstream: https://github.com/realiti4/claude-swap

Adapted from it (checked against upstream commit 9aa6d02, renamed claude_swap and cswap to altero):

- the modules under `src/altero/` and the tests under `tests/` (with their fixtures `sample_config.json` and the stylesheet `tui/altero.tcss`) that have a counterpart in upstream's `src/claude_swap/` and `tests/`
- `pyproject.toml` and `.github/workflows/publish.yml`

Written for Altero, not derived: the macOS widget (`widget/`), `packaging/`, `bundle.py`, `snapshot_json.py`, `state_watch.py`, `usage_history.py`, `widget_requests.py` and their tests, `ARCHITECTURE.md`, `TESTING.md`, and the CI workflow.

The original licence, reproduced as required:

```
MIT License

Copyright (c) 2026 Onur Cetinkol

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
