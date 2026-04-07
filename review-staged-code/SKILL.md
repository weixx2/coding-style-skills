---
name: review-staged-code
description: >-
  Review all changed code in the current workspace. Use when the user says
  "review代码", "帮我review", "review一下", or asks to review their changes.
  Covers staged files, unstaged modifications, and recent commits.
---

# Review Changed Code

## Trigger

When the user asks to "review代码" or similar, review changed files across git repositories.

## Step 1: Determine Repositories

The workspace contains multiple git sub-repositories under a common prefix path ending with `\wpsmain\Coding` (e.g., `Coding\plugin_bundle`, `Coding\plugin_support_bundle`).

**If the user specifies which repositories or files to review**, use those directly.

**If not specified**, use the AskQuestion tool to ask the user which repositories to review. List the known sub-repositories as options (e.g., `plugin_bundle`, `plugin_support_bundle`, etc.), with a "all" option.

## Step 2: Identify Changed Files

For each target repository, collect changes in priority order:

1. **Staged changes** (highest priority):
   ```bash
   git diff --cached --name-only
   ```

2. **Unstaged changes**:
   ```bash
   git diff --name-only
   ```

3. **Recent commits** (if user specifies a date or commit range):
   ```bash
   git log --since="YYYY-MM-DD" --name-only --pretty=format:""
   ```

Deduplicate file lists across the three sources.

## Step 2: Get Diffs

For each changed file, get the full diff:

- Staged: `git diff --cached -- <file>`
- Unstaged: `git diff -- <file>`
- Commits: `git diff <base>..HEAD -- <file>`

## Step 3: Understand Context

Before reviewing the diff, **read the surrounding code** of each changed function/method to understand:

- What the function does in the project's overall flow
- What data structures and objects are involved
- What the caller expects from this function
- What downstream functions will receive from this code

This context is essential for detecting logical errors that are correct in isolation but wrong in the project's flow.

## Step 4: Review Each File

Review in **strict priority order**. Stop and report Critical issues immediately.

### P0 — Crash Risk (HIGHEST PRIORITY)

These MUST be caught. For each changed line, verify:

- **Null pointer dereference**: Any pointer/smart pointer used without null check after acquisition (`get_XXX`, `Item`, `QueryInterface`, `GetDocument`, etc.)
- **Use-after-free / dangling pointer**: Object released or moved but still referenced
- **Uninitialized variables**: Local variables used before assignment, especially in early-return paths
- **Out-of-bounds access**: Array/container index without bounds check
- **COM reference counting**: `ks_stdptr` misuse — detach without matching release, raw pointer stored without AddRef
- **Stack overflow**: Unbounded recursion or very large stack allocations
- **Division by zero**: Divisor not checked before use

### P1 — Logic Errors in Project Flow

Check whether the change is **logically correct within the project's processing pipeline**:

- **Wrong execution order**: Does this code run at the right stage? Is the data it depends on already populated?
- **Missing skip/continue conditions**: Should certain items be filtered out before processing?
- **Incorrect container operations**: Modifying a container while iterating it, erasing from wrong container
- **Condition inversion**: `if (x)` vs `if (!x)`, `&&` vs `||`, `<` vs `<=`
- **Missing break/return/continue**: Fall-through in switch, missing early return after error
- **Wrong variable**: Using similarly named variable (e.g., `spParas` vs `spScopeParas`)
- **Data not cleared**: Accumulated state from previous invocation leaking into current one
- **Range/boundary errors**: Off-by-one in GCP ranges, `begin()` vs `end()`, inclusive vs exclusive

### P2 — Resource & Safety

- **Memory/resource leaks**: Acquired resource not released on all paths (including early returns)
- **Smart pointer misuse**: Constructing `ks_stdptr` from raw pointer that's already owned
- **Thread safety**: Shared state accessed without synchronization
- **Encoding corruption**: File BOM or line endings changed (CRLF ↔ LF)

### P3 — Code Quality

- **Variable shadowing**: Inner scope variable hiding outer scope variable
- **Unused variables**: Declared but never used
- **Redundant code**: Dead code, duplicate checks, unreachable branches
- **API misuse**: Wrong parameter type, missing output parameter check

Do NOT flag:
- Minor style preferences that don't affect correctness
- Pre-existing issues not introduced by this change
- Comments or naming conventions unless they cause confusion

## Step 5: Report

### Issues

Report issues grouped by priority, with **P0 first**:

**P0 — Crash Risk**
- `file.cpp:123` — `spRange` used without null check after `get_Range()`, will crash if paragraph has no range

**P1 — Logic Error**
- `file.cpp:456` — `elementOnlyParaIds` is checked in `extractResultData` but not populated until `extractFilterParaIds` runs later

**P2 — Resource/Safety**
- (none)

**P3 — Code Quality**
- `file.cpp:789` — Variable `spParas` shadows outer scope

### File Summary

Always end with a summary table listing **every file reviewed**:

| Repository | File | Source | P0 | P1 | P2 | P3 |
|---|---|---|---|---|---|---|
| plugin_bundle | src/kxwpsaiformatwidget.cpp | staged | 0 | 1 | 0 | 0 |
| plugin_support_bundle | kwpsaiformatcore/kwpsaiformatutil.cpp | unstaged | 0 | 0 | 0 | 1 |
