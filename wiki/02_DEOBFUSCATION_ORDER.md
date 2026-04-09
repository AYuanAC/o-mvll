# Deobfuscation Order

Use this page when you want the shortest practical answer to "in what order should I undo O-MVLL?"

## Recommended Order

1. Remove prologue noise and break-CFG thunks.
2. Recover direct calls from indirect-call shares.
3. Recover direct branches from indirect branch tables.
4. Unflatten the CFG dispatcher.
5. Collapse duplicated basic blocks.
6. Inline outlined helper functions.
7. Simplify arithmetic MBA templates and opaque constants.
8. Rebuild typed field and global accesses from byte-offset arithmetic.
9. Decode encoded strings and replace decode wrappers with cleartext references.

## Why This Order Works

- Steps 1 to 4 remove structural control-flow noise first.
- Steps 5 and 6 reduce graph size after the major dispatch transforms are gone.
- Step 7 is more effective once helper wrappers and dispatcher scaffolding are removed.
- Steps 8 and 9 are mostly local data cleanups and are easiest once the control flow is readable.

## Fast Heuristic

If you only have native code and limited time:

1. Find and bypass break-CFG trampolines.
2. Reconstruct direct calls and direct branches.
3. Identify the flattening loop and rebuild the CFG.
4. Let symbolic simplification clean the expression noise.

## Primary Step Pages

- [steps/01_PROLOGUES_AND_BREAK_CFG.md](steps/01_PROLOGUES_AND_BREAK_CFG.md)
- [steps/02_INDIRECT_CALLS.md](steps/02_INDIRECT_CALLS.md)
- [steps/03_INDIRECT_BRANCHES.md](steps/03_INDIRECT_BRANCHES.md)
- [steps/04_CFG_FLATTENING.md](steps/04_CFG_FLATTENING.md)
- [steps/05_BASIC_BLOCK_DUPLICATION.md](steps/05_BASIC_BLOCK_DUPLICATION.md)
- [steps/06_FUNCTION_OUTLINING.md](steps/06_FUNCTION_OUTLINING.md)
- [steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md](steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md)
- [steps/08_OPAQUE_FIELD_ACCESS.md](steps/08_OPAQUE_FIELD_ACCESS.md)
- [steps/09_STRING_ENCODING.md](steps/09_STRING_ENCODING.md)
