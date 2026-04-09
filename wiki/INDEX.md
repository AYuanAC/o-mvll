# O-MVLL Reverse-Engineering Wiki Index

This wiki is organized for LLM retrieval and reverse-engineering reference.

Use it when you need:

- the actual implemented pass pipeline
- a deobfuscation order that matches this repository
- source-backed snippets for each inversion step
- the inferred VM design that would fit O-MVLL, while keeping clear that no VM pass ships today

Snippets in this wiki are representative, not exhaustive. The authoritative implementation is always the source tree.

## Read First

1. [01_REPO_AND_PIPELINE.md](01_REPO_AND_PIPELINE.md)
2. [02_DEOBFUSCATION_ORDER.md](02_DEOBFUSCATION_ORDER.md)
3. [03_VM_DESIGN_INFERENCE.md](03_VM_DESIGN_INFERENCE.md)

## Step Documents

1. [steps/01_PROLOGUES_AND_BREAK_CFG.md](steps/01_PROLOGUES_AND_BREAK_CFG.md)
2. [steps/02_INDIRECT_CALLS.md](steps/02_INDIRECT_CALLS.md)
3. [steps/03_INDIRECT_BRANCHES.md](steps/03_INDIRECT_BRANCHES.md)
4. [steps/04_CFG_FLATTENING.md](steps/04_CFG_FLATTENING.md)
5. [steps/05_BASIC_BLOCK_DUPLICATION.md](steps/05_BASIC_BLOCK_DUPLICATION.md)
6. [steps/06_FUNCTION_OUTLINING.md](steps/06_FUNCTION_OUTLINING.md)
7. [steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md](steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md)
8. [steps/08_OPAQUE_FIELD_ACCESS.md](steps/08_OPAQUE_FIELD_ACCESS.md)
9. [steps/09_STRING_ENCODING.md](steps/09_STRING_ENCODING.md)

## Topic Lookup

- "What protections are actually implemented?"
  Read [01_REPO_AND_PIPELINE.md](01_REPO_AND_PIPELINE.md).

- "What order should I deobfuscate in?"
  Read [02_DEOBFUSCATION_ORDER.md](02_DEOBFUSCATION_ORDER.md).

- "How does the flattening state machine work?"
  Read [steps/04_CFG_FLATTENING.md](steps/04_CFG_FLATTENING.md).

- "How are indirect calls reconstructed?"
  Read [steps/02_INDIRECT_CALLS.md](steps/02_INDIRECT_CALLS.md).

- "How are indirect branches reconstructed?"
  Read [steps/03_INDIRECT_BRANCHES.md](steps/03_INDIRECT_BRANCHES.md).

- "How do outlined and duplicated blocks collapse back?"
  Read [steps/05_BASIC_BLOCK_DUPLICATION.md](steps/05_BASIC_BLOCK_DUPLICATION.md) and [steps/06_FUNCTION_OUTLINING.md](steps/06_FUNCTION_OUTLINING.md).

- "How do the arithmetic and constant templates simplify?"
  Read [steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md](steps/07_ARITHMETIC_AND_OPAQUE_CONSTANTS.md).

- "How are encoded strings recovered?"
  Read [steps/09_STRING_ENCODING.md](steps/09_STRING_ENCODING.md).

- "Does this repo contain a virtualization pass?"
  Read [03_VM_DESIGN_INFERENCE.md](03_VM_DESIGN_INFERENCE.md).

## Primary Source Files

- `src/core/plugin.cpp`
- `src/include/omvll/ObfuscationConfig.hpp`
- `src/passes/cfg-flattening/ControlFlowFlattening.cpp`
- `src/passes/break-cfg/BreakControlFlow.cpp`
- `src/passes/indirect-call/IndirectCall.cpp`
- `src/passes/indirect-branch/IndirectBranch.cpp`
- `src/passes/basic-block-duplicate/BasicBlockDuplicate.cpp`
- `src/passes/function-outline/FunctionOutline.cpp`
- `src/passes/arithmetic/Arithmetic.cpp`
- `src/passes/opaque-constants/OpaqueConstants.cpp`
- `src/passes/opaque-constants/GenOpaque.cpp`
- `src/passes/opaque-field-access/OpaqueFieldAccess.cpp`
- `src/passes/string-encoding/StringEncoding.cpp`
- `src/passes/string-encoding/Routines.cpp`
- `src/passes/Metadata.cpp`
- `src/core/utils.cpp`

## Quick Facts

- O-MVLL does not currently register a virtualization pass.
- The strongest implemented structural transform is CFG flattening.
- Many protections are local templates and simplify well once identified.
- LLVM IR or bitcode is much easier to clean than a final native binary.
