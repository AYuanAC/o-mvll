# Step 07: Arithmetic And Opaque Constants

Keywords: `Arithmetic`, MBA, `OpaqueConstants`, template simplification, symbolic reduction

Use this page when the code contains algebraic noise around simple arithmetic or constants.

## Relevant Implementation

- `src/passes/arithmetic/Arithmetic.cpp`
- `src/passes/opaque-constants/OpaqueConstants.cpp`
- `src/passes/opaque-constants/GenOpaque.cpp`

## Representative Snippets

### Arithmetic MBA templates

```cpp
// XOR
return BinaryOperator::CreateSub(Builder.CreateOr(X, Y),
                                 Builder.CreateAnd(X, Y), "mba_xor1");

// ADD
return BinaryOperator::CreateAdd(Builder.CreateAnd(X, Y),
                                 Builder.CreateOr(X, Y), "mba_add1");

// SUB
return BinaryOperator::CreateAdd(
    Builder.CreateAdd(X, Builder.CreateNot(Y)),
    ConstantInt::get(X->getType(), 1), "mba_sub2");
```

Source: `src/passes/arithmetic/Arithmetic.cpp`

### Opaque constant templates

```cpp
// zero
Value *Xor1 = attachMDOpaqueCst(IRB.CreateXor(X, Y));
Value *Xor2 = attachMDOpaqueCst(IRB.CreateXor(Y, X));
Value *Zero = attachMDOpaqueCst(IRB.CreateSub(Xor1, Xor2));

// one
Value *Or = attachMDOpaqueCst(IRB.CreateOr(Even, ConstantInt::get(Ty, 1)));
Value *OpaqueOne =
    attachMDOpaqueCst(IRB.CreateAnd(Or, ConstantInt::get(Ty, 1)));
```

Source: `src/passes/opaque-constants/GenOpaque.cpp`

## Artifact Left Behind

- MBA substitutions for `add`, `sub`, `and`, `or`, `xor`.
- Small private helper wrappers named `__omvll_mba` that are usually inlineable.
- Opaque constants built from tiny fixed templates rather than arbitrary synthesis.

## Deobfuscation Logic

1. Inline `__omvll_mba` helpers if they survive optimization.
2. Apply peephole identities or symbolic simplification.
3. Constant-fold the result.

## High-Value Identities

- `(X | Y) - (X & Y) == X ^ Y`
- `(X & Y) + (X | Y) == X + Y`
- `X + ~Y + 1 == X - Y`
- `(X ^ Y) - (Y ^ X) == 0`
- `(Z | 1) & 1 == 1`

## Reconstruction Heuristic

These transforms are local. They are best removed after the large CFG transforms are gone, because then the value graph is smaller and more stable.

## Expected End State

After this step, expression trees shrink toward the original arithmetic and comparisons.
