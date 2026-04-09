# Repo And Pipeline

Use this page when you need a compact answer to "what does O-MVLL actually implement?"

## Core Conclusion

This repository ships an LLVM pass plugin with multiple obfuscation passes, but no virtualization pass.

The registered pass pipeline appears in `src/core/plugin.cpp`.

## Representative Pipeline Snippet

```cpp
PB.registerPipelineEarlySimplificationEPCallback(
    [&](ModulePassManager &MPM, OptimizationLevel Opt) {
      MPM.addPass(omvll::LoggerBind());
      MPM.addPass(omvll::AntiHook());
      MPM.addPass(omvll::FunctionOutline());
      MPM.addPass(omvll::StringEncoding());
      MPM.addPass(omvll::OpaqueFieldAccess());
      MPM.addPass(omvll::BasicBlockDuplicate());
      MPM.addPass(omvll::ControlFlowFlattening());
      MPM.addPass(omvll::BreakControlFlow());
      MPM.addPass(omvll::OpaqueConstants());
      MPM.addPass(omvll::Arithmetic());
      MPM.addPass(omvll::IndirectCall());
      MPM.addPass(omvll::IndirectBranch());
      MPM.addPass(omvll::Cleaning());
      return true;
    });
```

Source: `src/core/plugin.cpp`

## Config Surface

The public configuration interface is function-oriented. The key hooks are:

- `breakControlFlow`
- `controlFlowGraphFlattening`
- `obfuscateConstants`
- `obfuscateArithmetics`
- `antiHooking`
- `indirectBranch`
- `indirectCall`
- `basicBlockDuplicate`
- `functionOutline`

Representative snippet:

```cpp
virtual BreakControlFlowOpt breakControlFlow(llvm::Module *M,
                                             llvm::Function *F) = 0;

virtual ControlFlowFlatteningOpt
controlFlowGraphFlattening(llvm::Module *M, llvm::Function *F) = 0;

virtual IndirectBranchOpt indirectBranch(llvm::Module *M,
                                         llvm::Function *F) = 0;
```

Source: `src/include/omvll/ObfuscationConfig.hpp`

## Implemented Protection Classes

### Structural passes

- `ControlFlowFlattening`
- `BreakControlFlow`
- `IndirectBranch`
- `IndirectCall`
- `BasicBlockDuplicate`
- `FunctionOutline`

### Expression and data passes

- `Arithmetic`
- `OpaqueConstants`
- `OpaqueFieldAccess`
- `StringEncoding`

### Environment and cleanup passes

- `AntiHook`
- `Cleaning`

## Reverse-Engineering Implication

The obfuscation is mostly recoverable through:

- thunk stripping
- CFG recovery
- inlining small private helpers
- constant propagation
- template simplification
- data decoding

This is not a bytecode VM. The correct mental model is "stacked LLVM IR transforms plus some target-specific native stubs."
