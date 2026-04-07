---
name: coding-style
description: >-
  Enforce coding style conventions: code reuse, deduplication, and
  early-return patterns. Use when writing, generating, or reviewing
  C/C++ code in the project.
---

# Coding Style

## Rule 1: Reuse Existing Utilities

Before writing any general-purpose or utility-style code, search the project's existing utils/helper files for similar functionality.

1. Use Grep or SemanticSearch to find related functions in files matching `*utils*`, `*helper*`, `*common*`, `*util.*`.
2. If a similar function exists, reuse it directly or extend it (without breaking existing callers).
3. Only create new utility code when no suitable existing implementation is found.

## Rule 2: No Redundant Code

When generating new code that contains duplicated logic:

1. Extract repeated blocks (3+ lines appearing in 2+ places) into a dedicated function.
2. Replace all duplicate sites with calls to the extracted function.
3. Name the function clearly to reflect its purpose.

## Rule 3: Early Return

When writing or modifying code with multiple conditional checks:

1. **Invert conditions and return/break early** instead of nesting deeper.
2. **Use `do { ... } while (false)` + `break`** when early `return` is not possible (e.g., cleanup needed after the block).
3. **Never nest more than 2 levels of `if`** — refactor with early exits.

### Bad — deeply nested

```cpp
void foo(Widget* w)
{
    if (w)
    {
        auto* doc = w->document();
        if (doc)
        {
            auto* view = doc->activeView();
            if (view)
            {
                view->refresh();
            }
        }
    }
}
```

### Good — early return

```cpp
void foo(Widget* w)
{
    if (!w)
        return;
    auto* doc = w->document();
    if (!doc)
        return;
    auto* view = doc->activeView();
    if (!view)
        return;
    view->refresh();
}
```

### Good — do-while(false) when return is not an option

```cpp
void bar()
{
    int result = -1;
    do
    {
        auto* mgr = getManager();
        if (!mgr)
            break;
        auto* task = mgr->currentTask();
        if (!task)
            break;
        result = task->execute();
    } while (false);

    reportResult(result);
}
```
