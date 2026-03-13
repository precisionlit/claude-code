# Test Coverage Analysis

## Executive Summary

This codebase contains **~1,230 lines of production code** (Python and TypeScript) across 17 source files with **zero automated test coverage**. There are no test frameworks configured, no test files, and no CI-driven test suites. The only testing infrastructure consists of inline `if __name__ == '__main__'` blocks and a shell-based `test-hook.sh` utility script.

---

## Current State

| Category | Count |
|----------|-------|
| Python source files | 12 |
| TypeScript source files | 5 |
| Automated test files | 0 |
| Test frameworks configured | 0 |
| Code coverage tooling | None |

### Existing "Tests"

- `plugins/hookify/core/config_loader.py` — inline `__main__` block with one frontmatter parse example
- `plugins/hookify/core/rule_engine.py` — inline `__main__` block with one rule match/no-match example
- `plugins/plugin-dev/skills/hook-development/scripts/test-hook.sh` — shell utility for manual hook testing

These are not automated, not part of any CI pipeline, and cover only a tiny fraction of behavior.

---

## Priority Areas for Test Improvement

### 1. CRITICAL — Hookify Rule Engine (`plugins/hookify/core/rule_engine.py`, 313 lines)

This is the most complex and security-critical module. It decides whether to **block or allow tool execution** based on pattern matching rules.

**What needs testing:**

- **`evaluate_rules()`** — Blocking rules should take priority over warnings. Multiple matching rules should produce combined messages. Different event types (Stop, PreToolUse, PostToolUse) produce different response formats.
- **`_matches_tool()`** — Wildcard `*` matching, pipe-delimited `Edit|Write` patterns, exact matches, and non-matches.
- **`_check_condition()`** — All 6 operators: `regex_match`, `contains`, `equals`, `not_contains`, `starts_with`, `ends_with`. Edge cases with empty strings, None values.
- **`_extract_field()`** — Field extraction across tool types (Bash, Write, Edit, MultiEdit). Stop event fields (`reason`, `transcript` with file I/O). UserPromptSubmit fields. Fallthrough to `None` for unknown fields.
- **`_regex_match()`** — Valid regex, invalid regex (graceful failure), LRU cache behavior.
- **Transcript file reading** — FileNotFoundError, PermissionError, UnicodeDecodeError paths.

**Suggested test count: ~40-50 unit tests**

### 2. CRITICAL — Hookify Config Loader (`plugins/hookify/core/config_loader.py`, 297 lines)

Custom YAML frontmatter parser — inherently fragile and prone to edge-case failures.

**What needs testing:**

- **`extract_frontmatter()`** — Valid frontmatter, missing `---` delimiters, empty frontmatter, boolean coercion (`true`/`false`), quoted strings, nested list items, inline dict items (`key: val, key2: val2`), multi-line dict items, comments, empty lines, indentation edge cases.
- **`Rule.from_dict()`** — New-style conditions list, legacy simple pattern, event-to-field inference (`bash`→`command`, `file`→`new_text`), defaults for missing keys, `enabled` flag.
- **`Condition.from_dict()`** — Default operator (`regex_match`), missing fields.
- **`load_rules()`** — File discovery via glob, event filtering, disabled rule exclusion, I/O error handling, parse error handling.
- **`load_rule_file()`** — Valid files, missing frontmatter, all 6 exception handler paths (IOError, ValueError, KeyError, UnicodeDecodeError, etc.).

**Suggested test count: ~30-40 unit tests**

### 3. HIGH — Hookify Hook Entry Points (`plugins/hookify/hooks/`, 4 files, ~257 lines)

These are the stdin-reading entry points that Claude Code invokes directly.

**What needs testing:**

- JSON parsing of stdin input (valid and malformed)
- `CLAUDE_PLUGIN_ROOT` environment variable handling
- `sys.path` manipulation for module imports
- Correct delegation to `load_rules()` and `evaluate_rules()`
- Output format (JSON to stdout)
- Error handling when imports fail
- Empty stdin / EOF handling

**Suggested test count: ~15-20 integration tests**

### 4. HIGH — Security Guidance Hook (`plugins/security-guidance/hooks/security_reminder_hook.py`, 280 lines)

Security-critical: decides when to warn users about vulnerabilities in code they're writing.

**What needs testing:**

- **`check_patterns()`** — All 9 security patterns: GitHub Actions workflow path detection, `child_process.exec`, `new Function`, `eval(`, `dangerouslySetInnerHTML`, `document.write`, `.innerHTML =`, `pickle`, `os.system`. Path normalization. Content with no matches returns `(None, None)`.
- **`extract_content_from_input()`** — Write, Edit, MultiEdit tool types. Unknown tool types return empty string. Empty/missing edits list.
- **`load_state()` / `save_state()`** — Session isolation, corrupt JSON recovery, missing directory creation, file I/O errors.
- **`cleanup_old_state_files()`** — Files older than 30 days are removed, newer files are kept, missing directory handling, permission errors.
- **`main()`** — End-to-end: disabled via env var, non-relevant tools skip, first-time warning blocks (exit code 2), repeat warning allows (exit code 0).

**Suggested test count: ~30-35 unit tests**

### 5. MEDIUM — TypeScript Scripts (`scripts/`, 5 files, ~731 lines)

GitHub automation scripts for issue management.

**What needs testing:**

- **`auto-close-duplicates.ts`** (277 lines) — Duplicate detection algorithm, GitHub API response handling, comment analysis, reaction counting, error recovery.
- **`sweep.ts`** (151 lines) — Date calculations, pagination (up to 10 pages), label filtering, dry-run vs actual mode.
- **`backfill-duplicate-comments.ts`** (212 lines) — Comment content generation, API pagination, error handling.
- **`lifecycle-comment.ts`** (53 lines) — Template rendering with correct data.
- **`issue-lifecycle.ts`** (38 lines) — Configuration structure validation.

**Suggested test count: ~20-25 unit tests (with mocked GitHub API)**

---

## Recommended Test Infrastructure

### For Python (`hookify` + `security-guidance`)

```
Framework: pytest
Coverage:  pytest-cov
Structure:
  plugins/hookify/tests/
    test_config_loader.py
    test_rule_engine.py
    test_hooks_integration.py
  plugins/security-guidance/tests/
    test_security_reminder_hook.py
```

### For TypeScript (`scripts/`)

```
Framework: vitest (or jest with ts-jest)
Structure:
  scripts/__tests__/
    auto-close-duplicates.test.ts
    sweep.test.ts
    backfill-duplicate-comments.test.ts
```

---

## Estimated Effort

| Area | Tests Needed | Effort |
|------|-------------|--------|
| Rule Engine | ~40-50 | 1-2 days |
| Config Loader | ~30-40 | 1-2 days |
| Hook Entry Points | ~15-20 | 0.5-1 day |
| Security Guidance | ~30-35 | 1-2 days |
| TypeScript Scripts | ~20-25 | 1-2 days |
| **Total** | **~135-170** | **~5-9 days** |

---

## Quick Wins

These are the highest-value, lowest-effort tests to add first:

1. **`extract_frontmatter()` unit tests** — Pure function, no I/O, easy to test with string inputs. Catches the most likely regressions in the custom parser.
2. **`check_patterns()` unit tests** — Pure function, parametrizable across all 9 security rules. Directly validates security behavior.
3. **`_check_condition()` unit tests** — Pure function covering all 6 operators. Small test matrix, high coverage impact.
4. **`_matches_tool()` unit tests** — Trivial to write, validates critical gate logic.
5. **`extract_content_from_input()` unit tests** — Pure function, 4 tool types to cover.
