# Changelog

## 1.33.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.32.1 — work-in-progress checkpoint
- Added `test_cli_json_with_output` test for `--json --output` CLI combination, verifying JSON output with both `pptx_base64` and `output` fields
- All 14 pptx-compiler tests pass (13 original + 1 new CLI test)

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

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
