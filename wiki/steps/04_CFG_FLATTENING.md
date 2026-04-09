# Step 04: CFG Flattening

Keywords: `ControlFlowFlattening`, encoded state, dispatcher loop, switch variable, `Encode(id, X, Y)`

Use this page when a function has been rewritten into a loop with a state variable and a large switch.

## Relevant Implementation

- `src/passes/cfg-flattening/ControlFlowFlattening.cpp`
- `src/core/utils.cpp` for `reg2mem`

## Representative Snippets

### Encoded state function and transition helpers

```cpp
constexpr uint32_t Encode(uint32_t Id, uint32_t X, uint32_t Y) {
  return (Id ^ X) + Y;
}

IRB.CreateStore(ConstantInt::get(IRB.getInt32Ty(), encId), SV);
LoadInst *Val = IRB.CreateLoad(IRB.getInt32Ty(), SV, true);
IRB.CreateStore(
    IRB.CreateAdd(IRB.CreateXor(Val, ConstantInt::get(IRB.getInt32Ty(), X)),
                  ConstantInt::get(IRB.getInt32Ty(), Y)),
    SV, true);
IRB.CreateBr(Dispatch);
```

### Dispatcher construction

```cpp
AllocaInst *SwitchVar =
    EntryIR.CreateAlloca(EntryIR.getInt32Ty(), 0, "SwitchVar");

EntryIR.CreateStore(EntryIR.getInt32(Encode(SwitchEnc[FlattedBBs[0]], X, Y)),
                    SwitchVar);

LoadInst *LoadSwitchVar = FlatLoopEntryIR.CreateLoad(
    FlatLoopEntryIR.getInt32Ty(), SwitchVar, "SwitchVar");
SwitchInst *Switch = FlatLoopEntryIR.CreateSwitch(LoadSwitchVar, DefaultCase);
```

Source: `src/passes/cfg-flattening/ControlFlowFlattening.cpp`

## Artifact Left Behind

- A loop entry block and loop-end block.
- A live state slot, usually `SwitchVar`.
- A switch whose case values are encoded state IDs, not plain sequential integers.
- Tiny transition blocks that compute the next encoded state and branch back to the dispatcher.

## Deobfuscation Logic

1. Identify the dispatcher loop.
2. Treat each switch case block as a logical original block.
3. Trace each case terminator to the transition logic that writes the next state.
4. Map each encoded case value back to its destination case.
5. Rebuild a direct CFG from case-to-case edges.
6. Ignore the exact numeric IDs if necessary; structural equivalence is enough.

## Reconstruction Heuristic

```text
case ENC(A):
    ...
    state = ENC(B)
    goto dispatch

case ENC(C):
    ...
    state = cond ? ENC(D) : ENC(E)
    goto dispatch
```

becomes:

```text
A -> B
C -> D or E
```

## Important Note

The pass runs `reg2mem` after flattening. That means the recovered IR or decompiled code often contains extra stack traffic. Do not confuse that spill traffic with original program logic.

## Expected End State

After this step, the function should regain a normal multi-block CFG with explicit direct edges.
