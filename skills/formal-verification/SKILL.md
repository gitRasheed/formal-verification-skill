---
name: formal-verification
description: "Use for formal verification of invariants, concurrent protocols, arithmetic and unsafe code, or for proving and auditing Lean 4 theorems. Covers TLA+, Quint, Kani, ESBMC, Verus, OpenJML, Lean and Mathlib. Use when escalating a state-audit finding or changing proof bounds, solvers or slow harnesses. Skip routine unit, UI and CRUD tests."
---

# Formal Verification

## 1. Define the claim

- Derive invariants, theorem statements and relationships between constants from requirements before inspecting implementation details where practical. Freeze the spec. Never weaken a property or assume away a case to make a check pass.
- For a mathematical theorem in Lean, go to §4 and report the result with its hypotheses.
- For implementation claims, identify the code and inputs covered. Extend existing specs, harnesses and proofs. Compare covered code with the last verified revision, including moved functions, new writers and changes to state fields or constants. Distinguish model drift from an intentional contract change or a defect.
- Map modeled transitions to their implementations. Check that the state shape and constants still match. Compare traces against the real public API using independently derived expectations. A proof over rationals leaves floating-point behavior to check. If a faithful model or extracted kernel is impractical, use runtime tests or fuzzing and say what remains unproved.

## 2. Choose a verifier

Use TLA+ or Quint for protocols, loom, Lincheck or Fray for thread interleavings, Kani or ESBMC for bounded code checks, and Verus, OpenJML or Lean for deductive proofs. Before enumerating a finite domain, count combinations across all inputs.

## 3. Check what ran

Inspect the verifier’s own exit status, even through a pipeline. Check the output for the intended targets, properties, bounds and skipped checks.

- Time each harness, verify which solver ran, and prove any bound reduction preserves the property.

- **Kani.** Contradictory assumptions can yield `SUCCESSFUL` with unreachable assertions. Place `kani::cover!` after the assumptions and check every expected cover by name. Require zero failed checks. Replay counterexamples as tests.
- **Verus.** Use `--no-cheating` where supported. Check that the verified count is positive and covers the intended functions with zero errors. Inspect vacuous postconditions, contradictory preconditions, `external_body` and differences between verified and shipped code.
- **ESBMC.** Keep unwinding assertions enabled. Check that the target body is present in the verification build and a reachable `assert(false)` probe fails. Report any loops whose bounds were insufficient.
- **TLA+ and Quint.** Distinguish simulation, bounded exploration and exhaustive checking of a finite model. For Quint, check the backend and bounds behind `[ok]`. For tractable finite models, prefer exhaustive TLC exploration. State the model constraints. Keep separately observable actions distinct, including lock releases.
- **TLC.** For exhaustive search, confirm completion with an empty queue. Investigate unexpected zero coverage (`0:0`) and test reachability with a probe. Keep deadlock checks enabled for blocking protocols (`-deadlock` disables them). Avoid `SYMMETRY` for liveness. If progress depends on fairness, remove that assumption and look for a counterexample. When a probe deliberately violates an invariant, check its name. Exit `12` can also signal a different violation.
- **Concurrency.** Check which schedules and memory behaviors the tool explores. Even synchronized accesses can occur in the wrong order. Label any delays injected to reproduce a failure.

## 4. Lean 4 and Mathlib

Preserve frozen statements, toolchain and lockfiles. Check whether the hypotheses can hold together. Look for unintended arithmetic such as truncated `Nat` subtraction, division by zero or `1 / 2` evaluated in `Nat`. If the statement is false or misformalized, present the counterexample or discrepancy before changing anything.

1. Build every module in scope explicitly. A successful default build can miss a module or leave a `sorry` warning.
2. Check `#print axioms` on each claimed theorem against the allowed set (normally `propext`, `Classical.choice`, `Quot.sound`). Reject `sorryAx` and unapproved dependencies, including those introduced by `native_decide`. Inspect propositions supplied as arguments separately.
3. Scan the relevant modules and local dependencies for `sorry`, `admit`, new axioms and disabled kernel checks such as `debug.skipKernelTC`. For executable claims, inspect whether `opaque`, `partial`, `unsafe`, `@[implemented_by]` or `@[extern]` leave a gap between the logical definition and the code that runs.
4. Replay the relevant modules with `lake env leanchecker` when available. When setting up or auditing the checker, confirm it rejects a known invalid proof.
5. For frozen challenges, compare statements with `lake comparator` where configured. Otherwise check the full set of frozen spec paths and their contents against the baseline.

## 5. Challenge implementation claims

Before treating a proof as evidence of correctness, ask what incorrect implementation would make the theorem false.

Choose verification bounds that allow the bugs you're looking for to occur. A single-element list cannot expose a reversed comparison.

- Mutate the real code one change at a time. Keep the spec fixed and revert your mutations afterwards. Mutating only the model tests the spec. Check the implementation separately.
- Try an inverted guard, a missing effect or lock, or a past defect. For stateful operations, change only the observable output or corrupt state that should stay untouched.
- Confirm the mutant ran and the intended verifier rejected it for the expected named property or reason. Build errors, timeouts and failures in earlier tests don’t count.
- Check when success is required and what may change on success or failure, including rollback. Success-only postconditions can let an implementation reject every input. Avoid deriving expected values from a sibling path that could share the bug.

## 6. Assess and report findings

Replay model counterexamples through a public entry point. State what makes the failure reachable and what breaks. Label internal-only or model-only findings. Check sibling callers and prior reports before claiming novelty.

Match claim strength strictly to what actually ran, including the bounds, platforms and configurations verified. Distinguish what you proved from what you tested. Do not edit product code unless asked. Get explicit approval before posting upstream.

## 7. CI

Extend existing verification jobs and keep their coverage records current. Otherwise keep experiments isolated and offer to integrate the checks or remove the scratch files.
