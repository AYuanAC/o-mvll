# Step 02: Indirect Calls

Keywords: `IndirectCall`, shares, `share2 - share1`, constant arrays, reconstructed callee

Use this page when direct calls have been rewritten into indirect calls through two private constant arrays.

## Relevant Implementation

- `src/passes/indirect-call/IndirectCall.cpp`

## Representative Snippet

```cpp
Constant *TargetAddr = ConstantExpr::getPtrToInt(Callee, IntPtrTy);
Constant *Share1 = ConstantInt::get(IntPtrTy, RandomVal);
Constant *Share2 = ConstantExpr::getAdd(TargetAddr, Share1);

auto *GVAddrShares1 =
    new GlobalVariable(M, ArrTy, true, GlobalValue::InternalLinkage,
                       ConstantArray::get(ArrTy, Shares1), ".icall.shares1");
auto *GVAddrShares2 =
    new GlobalVariable(M, ArrTy, true, GlobalValue::InternalLinkage,
                       ConstantArray::get(ArrTy, Shares2), ".icall.shares2");

Value *Share1 = Builder.CreateLoad(IntPtrTy, PtrS1, true);
Value *Share2 = Builder.CreateLoad(IntPtrTy, PtrS2, true);
Value *Address = Builder.CreateSub(Share2, Share1);
CI->setCalledOperand(Builder.CreateIntToPtr(Address, Builder.getPtrTy(0)));
```

Source: `src/passes/indirect-call/IndirectCall.cpp`

## Artifact Left Behind

- Two internal arrays holding aligned random shares and share-plus-address values.
- Each obfuscated call site reconstructs the callee as `share2 - share1`.
- Loads are marked volatile, which discourages optimization but does not hide the algebra.

## Deobfuscation Logic

1. Locate the two share arrays.
2. Pair each call site with the array index it uses.
3. Constant-fold `share2 - share1`.
4. Replace the indirect call target with the recovered direct callee.

## Reconstruction Heuristic

```text
callee_addr = shares2[idx] - shares1[idx]
rewrite indirect call -> direct call(callee_addr)
```

## Expected End State

After this step, call targets become explicit again, which improves CFG recovery and function naming.
