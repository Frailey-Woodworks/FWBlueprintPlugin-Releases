Title: Tear-sheet reliability fixes
- Regenerating a tear sheet keeps the previous sheet until the new one is complete. A failed run no longer leaves a half-finished sheet.
- Exports are verified file by file. A stale older file no longer counts as success, and partial exports are reported.
- Selection export keeps locked objects out of the frame, and preview/export always restore layer print weights.
- Labels with no clear spot get a fallback instead of silently overlapping.
