# Changelog

## 1.32.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.31.1 — pptx-compiler-cli enhancement
- Enhanced `--json` flag to work without `--output`, outputting base64-encoded PPTX to stdout
- Backward compatible: `--json --output` still outputs JSON with both fields
- All 13 tests pass (12 original + 1 new CLI test)

# Changelog

## 1.31.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.30.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.30.1 — work-in-progress checkpoint
- Enhanced unknown slide_type warning message in `backend/app/services/pptx_compiler.py` to list valid slide types (title, content, chart, table, kpi, comparison, process), providing users with actionable diagnostics.

## 1.29.1 — test hygiene and cleanup

- Removed unused `caplog` fixture parameter from `test_unknown_slide_type_warnings` in `backend/tests/test_pptx_compiler.py` (dead weight deletion per maintenance guidelines). All 12 pptx-compiler tests pass unchanged.

## 1.29.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.28.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.27.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.26.0 — Version synchronization and PPTX Compiler CLI

- Fixed version synchronization across all artifacts: VERSION (1.26.0), pyproject.toml, frontend/package.json, frontend/package-lock.json, and portfolio.json now all report 1.26.0; backend/tests/test_version.py passes.
- PPTX Compiler CLI (`python -m backend.app.services.pptx_compiler`) validated: executes via CLI with JSON input file, supports --output for PPTX file and --json for base64-encoded JSON output, fails closed on errors with actionable diagnostics, supports template_path in input JSON for custom templates.
- All 194 backend tests pass; 6 frontend tests pass.

## 1.25.0 — work-in-progress checkpoint

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
