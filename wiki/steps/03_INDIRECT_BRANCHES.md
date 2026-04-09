# Step 03: Indirect Branches

Keywords: `IndirectBranch`, `BlockAddress`, jump table, `indirectbr`, shuffled targets

Use this page when a branch or switch has become a select chain into a private block-address table followed by `indirectbr`.

## Relevant Implementation

- `src/passes/indirect-branch/IndirectBranch.cpp`

## Representative Snippet

```cpp
auto *JumpTable = new GlobalVariable(
    M, ArrayTy, true, GlobalValue::PrivateLinkage,
    ConstantArray::get(ArrayTy, ShuffledBlockAddrs), "indbr.block_addresses");

auto CreateGEPForIdx = [&](BasicBlock *Dest) -> Value * {
  unsigned Idx = BlockToIdx[Dest];
  return Builder.CreateInBoundsGEP(JumpTable->getValueType(), JumpTable,
                                   {Zero, ConstantInt::get(IndexTy, Idx)});
};

LoadFrom = Builder.CreateSelect(BI->getCondition(),
                                CreateGEPForIdx(BI->getSuccessor(0)),
                                CreateGEPForIdx(BI->getSuccessor(1)));

auto *IBI = Builder.CreateIndirectBr(
    Builder.CreateLoad(Builder.getPtrTy(), LoadFrom),
    TI->getNumSuccessors());
```

Source: `src/passes/indirect-branch/IndirectBranch.cpp`

## Artifact Left Behind

- A private constant table of `BlockAddress` values.
- A select tree or compare chain that chooses an index or pointer into that table.
- An `indirectbr` whose legal destinations are already listed.

## Deobfuscation Logic

1. Read the private jump table and map indices back to basic blocks.
2. Trace the `select` or compare chain feeding the load.
3. Recover the original successor mapping.
4. Replace the `indirectbr` with the direct branch or switch it encodes.

## Reconstruction Heuristic

```text
table[idx0] -> BB_A
table[idx1] -> BB_B

if condition then load idx0 else load idx1
=> condbr condition, BB_A, BB_B
```

## Expected End State

After this step, successor edges are direct again and can be fed into later CFG reconstruction.
