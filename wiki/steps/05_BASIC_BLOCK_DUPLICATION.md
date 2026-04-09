# Step 05: Basic Block Duplication

Keywords: `BasicBlockDuplicate`, cloned block, coinflip, isomorphic branches

Use this page when a block splits into two nearly identical successors selected by a random boolean.

## Relevant Implementation

- `src/passes/basic-block-duplicate/BasicBlockDuplicate.cpp`

## Representative Snippets

### Duplicate a block and branch on a random coinflip

```cpp
BasicBlock *OldBB = SplitBlock(BB, SplitPt);
BasicBlock *NewBB = CloneBasicBlock(OldBB, VMap, ".clone", BB->getParent());
remapInstructionsInBlocks(Blocks, VMap);

BB->getTerminator()->eraseFromParent();
Value *Cond = Builder.CreateCall(CoinflipCallee, {});
Builder.CreateCondBr(Cond, NewBB, OldBB);
```

### Coinflip helper

```cpp
auto *LRand64Call = Builder.CreateCall(LRand48);
Value *LSB = Builder.CreateAnd(LRand64Call, ConstantInt::get(I64Ty, 1));
Value *Cmp = Builder.CreateICmpNE(LSB, ConstantInt::get(I64Ty, 0));
Builder.CreateRet(Cmp);
```

Source: `src/passes/basic-block-duplicate/BasicBlockDuplicate.cpp`

## Artifact Left Behind

- A pre-block that calls `__omvll_coinflip`.
- Two successors with near-identical instruction streams.
- Extra phi-repair nodes at merge points.

## Deobfuscation Logic

1. Inline or model `__omvll_coinflip` as nondeterministic noise.
2. Compare both branch targets structurally.
3. If they are equivalent modulo renamed SSA values, collapse them into one canonical block.
4. Rebuild any phi nodes at the merge point after removing the duplicate.

## Reconstruction Heuristic

```text
if coinflip():
    cloned_block()
else:
    original_block()
```

If both arms compute the same semantics, replace the whole branch with a single edge into one block body.

## Expected End State

After this step, duplicate branches disappear and the CFG becomes smaller and easier to simplify.
