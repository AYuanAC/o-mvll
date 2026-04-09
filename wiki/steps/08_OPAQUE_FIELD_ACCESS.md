# Step 08: Opaque Field Access

Keywords: `OpaqueFieldAccess`, struct offset, byte-pointer GEP, protected field access

Use this page when typed field or global accesses have become `i8*` plus arithmetic on constant offsets.

## Relevant Implementation

- `src/passes/opaque-field-access/OpaqueFieldAccess.cpp`

## Representative Snippets

### Struct field read

```cpp
uint64_t ComputedOffset =
    DL.getStructLayout(&S)->getElementOffset(OffVal->getLimitedValue());

Value *OpaqueOffset =
    IRB.CreateAdd(ConstantInt::get(IRB.getInt32Ty(), 0),
                  ConstantInt::get(IRB.getInt32Ty(), ComputedOffset));

Value *NewGEP = IRB.CreateInBoundsGEP(IRB.getInt8Ty(),
                                      GEP.getPointerOperand(), OpaqueOffset);
GEP.replaceAllUsesWith(NewGEP);
```

### Buffer or global access

```cpp
Value *OpaqueOffset = IRB.CreateSub(
    ConstantInt::get(IRB.getInt32Ty(), OpOffset->getLimitedValue()),
    ConstantInt::get(IRB.getInt32Ty(), 0));
```

Source: `src/passes/opaque-field-access/OpaqueFieldAccess.cpp`

## Artifact Left Behind

- Typed struct or global accesses become byte-pointer arithmetic.
- Offsets are wrapped in trivial expressions like `add 0, off`, `sub off, 0`, or split sums.
- Metadata may mark some loads and stores as protected field accesses.

## Deobfuscation Logic

1. Constant-fold the offset expression.
2. Use the module data layout to map the byte offset back to a field index when possible.
3. Rebuild the typed GEP or field access.

## Reconstruction Heuristic

```text
i8* base + 12
```

becomes:

```text
struct_ptr->field_3
```

if the structure layout says field 3 begins at byte offset 12.

## Expected End State

After this step, the data model becomes typed again and struct/global semantics are much easier to recover.
