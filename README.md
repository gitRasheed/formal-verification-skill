# formal-verification

[Formal Verification](skills/formal-verification/SKILL.md) helps coding agents verify a claim and explain exactly what the evidence covers. Use it to check a protocol, verify an implementation or prove a theorem in Lean 4.

## How it works

1. **Define the claim.** Derive the property from the requirements and keep it fixed while checking the implementation.
2. **Check what ran.** Contradictory assumptions can leave a Kani assertion unreachable even when verification succeeds. Check the named coverage goals. For TLA+ and Quint, distinguish sampled traces from exhaustive exploration of a finite model.
3. **Challenge the check.** Introduce a plausible defect and confirm the intended property catches it. A one-element input cannot expose a reversed comparison in a sort.
4. **Audit Lean proofs.** Check the statement, build the relevant modules, inspect dependencies and replay the proof. For frozen challenges, compare the final statement with the original.
5. **Report the scope.** Explain the bounds, platforms and configurations checked. Replay model counterexamples against the implementation before claiming a product defect.

## Install and use

```bash
npx skills add https://github.com/gitRasheed/formal-verification-skill --skill formal-verification -g
```

Add `-a claude-code`, `-a codex`, or `-a antigravity` for a single harness. Run it with `/formal-verification` or `$formal-verification`, optionally scoped to a path or area:

```text
/formal-verification src/consensus
```

Works well alongside [state-audit](https://github.com/gitRasheed/state-audit-skill): map implicit state machines with `/state-audit`, then verify concurrency or invariant claims with `/formal-verification`.
