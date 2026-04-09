# VM Design Inference

Use this page when you need the inferred answer to "what VM would fit this codebase?" while keeping clear that no VM pass is implemented today.

## Core Conclusion

O-MVLL does not currently implement a virtualization pass.

The repository contains:

- no VM pass registration in `src/core/plugin.cpp`
- no virtualization hook in `src/include/omvll/ObfuscationConfig.hpp`
- no VM pass directory in `src/passes/`

## What A Matching VM Would Most Likely Be

If virtualization were added in the style of this codebase, it would likely be:

- an LLVM-IR virtualizer, not an ISA emulator
- one VM instance per protected function
- a slot-based execution model derived from `reg2mem`
- an encoded dispatcher loop derived from the flattening pass
- private bytecode blobs stored as module globals
- native call escape hatches for real external behavior

## Why That Follows From The Existing Code

### Flattening already provides the dispatcher model

`ControlFlowFlattening` already uses:

- a randomized per-block state ID
- an encoded live state variable
- a loop plus switch dispatcher
- opaque transitions back to the dispatcher

Source: `src/passes/cfg-flattening/ControlFlowFlattening.cpp`

### `reg2mem` already provides the right storage model

The utility layer already demotes escaped SSA values and phi nodes into stack storage.

Source: `src/core/utils.cpp`

### Private globals are already used for hidden runtime data

- `IndirectBranch` builds private jump tables.
- `IndirectCall` builds private constant share arrays.
- `StringEncoding` rewrites globals into encoded data plus private decode helpers.

Sources:

- `src/passes/indirect-branch/IndirectBranch.cpp`
- `src/passes/indirect-call/IndirectCall.cpp`
- `src/passes/string-encoding/StringEncoding.cpp`

## Likely VM Shape

Conceptually:

```c
struct VMContext {
  uint32_t pc;
  uint32_t dispatch_state;
  uint64_t flags;
  uint64_t slots[N];
};
```

And the native lowered code would likely resemble:

```c
for (;;) {
  op = decode(bytecode[ctx.pc], key);
  switch (ctx.dispatch_state) {
    case ENC(pc0): ...
    case ENC(pc1): ...
  }
}
```

## Main RE Implication

If such a VM were added, the native output would still not be a full CPU emulator. It would more likely be:

- private encoded bytecode
- a slot array for values
- an encoded dispatch loop
- periodic escapes back to native code

That is the design most consistent with the implementation patterns already present in O-MVLL.
