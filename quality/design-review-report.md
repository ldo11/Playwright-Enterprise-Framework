# Design Review Report — Playwright-Enterprise-Framework

- **Date**: `2026-12-25`
- **Scope**: `ui-ux`, `security`, `integration` (`database`: N/A — JSON file store `TestProduct/API/data.json`)
- **Mode**: **Read-only** for application and test source code (CI workflow modernized in `.github/workflows/test.yml` only)

## Summary

| Severity | Count | Status |
|---|---|---|
| Critical | 0 | — |
| High | 0 | — |
| Medium | 3 | Recommended follow-up |
| Low | 1 | Fixed in PR |

## Findings

### [DR-001] Runtime token store file committed inside demo API
- **Domain**: `security`
- **Severity**: `Medium`
- **Evidence**: `TestProduct/API/token.json` (contains 32 runtime demo token entries; values intentionally omitted/redacted).
- **Impact**: Committing generated token state files risks accidental leakage if reused outside a local mock API and creates noisy diffs.
- **Recommendation**: Add `TestProduct/API/token.json` and `TestProduct/API/*.log` to `.gitignore`, untrack them, and generate an empty store dynamically on server start.

### [DR-002] Outdated CI runtime versions and missing minimal permissions
- **Domain**: `integration`
- **Severity**: `Medium`
- **Evidence**: `.github/workflows/test.yml` — pinned Python 3.9, Node 18, and omitted top-level `permissions:`.
- **Impact**: Older runtimes approach EOL and workflows default to broader token permissions than needed.
- **Recommendation**: Upgraded to Python 3.12, Node 20, `permissions: { contents: read }`, JUnit XML output, and added `quality-traceability` matrix artifact upload. **Fixed in this PR.**

### [DR-003] Missing `[REQ-###][TC-###]` Pytest trace markers for automatic JUnit mapping
- **Domain**: `integration`
- **Severity**: `Medium`
- **Evidence**: `PlayWrightTest/tests/*.py` — tests use descriptive names without `@pytest.mark.trace("REQ-###", "TC-###")` markers yet.
- **Impact**: `quality.py` cannot automatically map raw Pytest JUnit results back to `quality/test-cases.json` until markers + `conftest.py` property hook are added.
- **Recommendation**: Adopt the `@pytest.mark.trace` hook from `.agents/skills/automation-test-implementation/references/adapter-pytest.md`.

### [DR-004] Missing MIT license file
- **Domain**: `ui-ux`
- **Severity**: `Low`
- **Evidence**: Repository root lacked `LICENSE`.
- **Impact**: Unclear reuse terms for portfolio reviewers.
- **Recommendation**: **Fixed in this PR** (added MIT `LICENSE`).

## Checklist Coverage

- **UI/UX**: `checked` — POM encapsulation in `PlayWrightTest/pages/` and form validation specs in `test_testproduct_ui.py`; axe-core check recommended as follow-up.
- **Database**: `N/A` — demo API uses file-backed `data.json` store (`TestProduct/API/store.js`).
- **Security**: `checked` — dedicated token/auth negative suites exist; `DR-001` flagged without quoting any token values.
- **Integration**: `checked` — CI modernized with JUnit XML and standalone HTML matrix artifact.
