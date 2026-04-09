# Step 06: Function Outlining

Keywords: `FunctionOutline`, `CodeExtractor`, helper functions, outlined block

Use this page when you see many small private helper functions that each correspond to one original block or region.

## Relevant Implementation

- `src/passes/function-outline/FunctionOutline.cpp`

## Representative Snippet

```cpp
SmallVector<BasicBlock *, 1> Region{BB};
CodeExtractor CE(Region);
if (!CE.isEligible())
  continue;

CodeExtractorAnalysisCache CEAC(F);
if (auto *OutlinedFn = CE.extractCodeRegion(CEAC)) {
  eraseLifetimeMarkers(OutlinedFn);
  ++Outlined;
}
```

Source: `src/passes/function-outline/FunctionOutline.cpp`

## Artifact Left Behind

- Small private helper functions produced from basic blocks or tiny regions.
- Call sites in the original function replacing the old inline region.
- Lifetime-marker cleanup after extraction.

## Deobfuscation Logic

1. Identify tiny private helpers that are only used from one or a few call sites.
2. Inline them back into the caller.
3. Re-run simplification so call/return scaffolding collapses.

## Reconstruction Heuristic

The outlined helper is usually not semantically novel. It is packaging. If a helper:

- has one caller
- is small
- mainly forwards values in and out

then inlining it is usually correct and desirable for readability.

## Expected End State

After this step, the recovered function regains locality and block-to-block continuity.
