---
name: preserve-file-encoding
description: >-
  Preserve file encoding (BOM, line endings) when editing source files.
  Use whenever editing or creating files, especially C/C++ source files
  in WPS Office codebase. Prevents C4819 compilation warnings and
  encoding corruption.
---

# Preserve File Encoding

## Rule

When editing any file, the file's original encoding properties **MUST** be preserved:
- **BOM (Byte Order Mark)**: If the file has a UTF-8 BOM (`EF BB BF`), it must remain after editing.
- **Line endings**: If the file uses CRLF (`\r\n`), it must not be changed to LF (`\n`), and vice versa.

## Before Editing

Before modifying a file for the first time in a session, detect its encoding:

```python
with open(filepath, 'rb') as f:
    head = f.read(500)
has_bom = head[:3] == b'\xef\xbb\xbf'
has_crlf = b'\r\n' in head
has_lf_only = b'\n' in head.replace(b'\r\n', b'')
```

## After Editing

After each edit tool call (`StrReplace`, `Write`) that may strip encoding, verify and restore:

```python
data = open(filepath, 'rb').read()
if had_bom and not data.startswith(b'\xef\xbb\xbf'):
    open(filepath, 'wb').write(b'\xef\xbb\xbf' + data)
```

## Batch Restoration

If multiple files were edited, restore all at once:

```python
for filepath, had_bom in tracked_files.items():
    data = open(filepath, 'rb').read()
    if had_bom and not data.startswith(b'\xef\xbb\xbf'):
        open(filepath, 'wb').write(b'\xef\xbb\xbf' + data)
```

## Verification

Always verify with `git diff` that the first line of each file does not show a BOM change like:

```diff
-﻿#include "stdafx.h"
+#include "stdafx.h"
```

If this pattern appears, BOM was lost and must be restored before proceeding.
