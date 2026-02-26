# Task Proposals from Codebase Review

These are four small, implementation-ready tasks found during review of `adventure_game.py`.

## 1) Typo Fix Task (Player-facing text)
**Goal:** Correct repeated spelling mistakes in prompts and narration.

**Examples to fix:**
- `lazer` → `laser`.
- `suppossed` → `supposed`.
- `couryard` → `courtyard`.
- `staute` → `statue`.
- `supressent` → `suppressant`.
- `effectivly` → `effectively`.

**Done when:**
- Misspellings in `st.write(...)` and `st.text_input(...)` text are corrected.
- Any input-option text changes remain consistent with accepted inputs.

---

## 2) Bug Fix Task (Unreachable "home" ending)
**Goal:** Fix the branch check that currently prevents the "home" outcome.

**Current buggy code:**
```python
if home.lower == 'home':
```

**Issue:** `home.lower` is a method object. Comparing it to `'home'` is always false, so the "home" branch never executes.

**Fix target:**
```python
if home.lower() == 'home':
```

**Done when:**
- Choosing "home" reaches the home ending.
- Choosing "stay" reaches the stay ending.

---

## 3) Comment/Documentation Discrepancy Task
**Goal:** Align header/comments with the actual file and imports.

**Discrepancies:**
- Header says `File: click_and_point.py`, but file is `adventure_game.py`.
- Comment says `# Importing the end story function`, but imports are `sys`, `time`, and `os`.

**Done when:**
- Header filename matches the real filename.
- Misleading or stale comments are corrected or removed.

---

## 4) Test Improvement Task (Regression protection)
**Goal:** Add deterministic tests around branch logic and key outcomes.

**Recommended approach:**
1. Extract small pure helper functions for normalization and decision checks.
2. Add `pytest` tests for:
   - valid/invalid option normalization,
   - the corrected home/stay branch behavior,
   - one failure ending and one success ending path.

**Done when:**
- Tests run locally in a repeatable way.
- At least one test would fail before the bug fix and pass after it.
