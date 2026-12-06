# Third-party notices

Altero is copyright Full Context Labs and licensed under the MIT License (see `LICENSE`). Portions of it derive from the following MIT-licensed project.

## claude-swap

Upstream: https://github.com/realiti4/claude-swap

Altero paths copied or adapted from it:

- `src/altero/` except `bundle.py` (adapted from `src/claude_swap/`; includes `tui/altero.tcss` from `tui/cswap.tcss`)
- `tests/` except `test_bundle.py` (adapted from upstream `tests/`, including `tests/fixtures/`)
- `ARCHITECTURE.md` and `TESTING.md` (adapted)
- `pyproject.toml` and `.github/workflows/publish.yml` (partly adapted)
- `widget/` Swift sources (adapted; the widget was reworked, so least certain)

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
