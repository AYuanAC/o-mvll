# Step 01: Prologues And Break-CFG Thunks

Keywords: `AntiHook`, `BreakControlFlow`, prologue data, thunk, cloned function, trampoline

Use this page when a function looks like a wrapper that computes another address and indirect-calls it.

## Relevant Implementation

- `src/passes/anti-hook/AntiHook.cpp`
- `src/passes/break-cfg/BreakControlFlow.cpp`

## Representative Snippets

### AntiHook prologue noise

```cpp
static const std::vector<PrologueInfoTy> AntiFridaPrologues = {
  {R"delim(
    mov x17, x17;
    mov x16, x16;
  )delim", 2},
  {R"delim(
    mov x16, x16;
    mov x17, x17;
  )delim", 2}
};
```

Source: `src/passes/anti-hook/AntiHook.cpp`

### Break-CFG trampoline core

```cpp
Function *ClonedF = CloneFunction(&F, VMap, &CCI);
F.deleteBody();

IRB.CreateStore(IRB.CreatePtrToInt(ClonedF, IRB.getInt64Ty()), VarFAddr, true);
Value *DstAddr = IRB.CreateAdd(
    OpaqueFAddr, ConstantInt::get(IRB.getInt64Ty(), PrologueSize));
Value *FuncPtr = IRB.CreateIntToPtr(FAddr, FTyPtrTy);
CallInst *Call = IRB.CreateCall(FTy, FuncPtr, Args);
```

Source: `src/passes/break-cfg/BreakControlFlow.cpp`

## Artifact Left Behind

- `AntiHook` injects a short AArch64 prologue chosen from a tiny fixed set.
- `BreakControlFlow` clones the original function body, then replaces the original symbol with a trampoline.
- The trampoline computes `cloned_function_address + prologue_size` and calls through that adjusted pointer.

## Deobfuscation Logic

1. Treat the public function as a thunk candidate if it does little beyond pointer arithmetic and one indirect call.
2. Identify the internal clone target.
3. Skip the injected prologue bytes at the clone entry.
4. Redirect analysis to the real cloned body.

## Reconstruction Heuristic

Pseudocode:

```text
if function_body == "load clone address -> add fixed delta -> inttoptr -> call":
    target = resolved_clone
    real_entry = target + prologue_size
    analyze(real_entry)
```

## Expected End State

After this step, the function should stop looking like a runtime thunk and start looking like its actual obfuscated body.
