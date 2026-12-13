# Formal Verification

[Formal Verification](skills/formal-verification/SKILL.md) is a verification skill for coding agents working with Kani, TLA+, Quint, ESBMC, Verus, OpenJML, and Lean 4. It keeps proofs honest by checking what actually ran, challenging passing harnesses with real bugs, and matching claim strength to the bounds verified.

## What Formal Verification catches

You ask an agent to verify with Kani that `transfer` preserves the total balance across two accounts. It writes this harness, runs `cargo kani`, sees `VERIFICATION:- SUCCESSFUL`, and reports the function proved.

```rust
#[kani::proof]
fn transfer_preserves_total() {
    let from: u64 = kani::any();
    let to: u64 = kani::any();
    let amount: u64 = kani::any();
    let before = from.saturating_add(to);

    if let Ok((new_from, new_to)) = transfer(from, to, amount) {
        assert_eq!(new_from + new_to, before);
    }
}
```

That proof passes even if `transfer` rejects every input with `Err`. Because the assertion only runs inside `if let Ok`, an always-failing implementation never reaches it. A contradictory `kani::assume` fails the same silent way.

Formal Verification checks reachability and challenges the proof before trusting a green run.

```rust
#[kani::proof]
fn transfer_preserves_total() {
    let from: u64 = kani::any();
    let to: u64 = kani::any();
    let amount: u64 = kani::any();
    kani::assume(from.checked_add(to).is_some());

    let result = transfer(from, to, amount);
    kani::cover!(result.is_ok(), "valid transfer succeeds");

    if amount > 0 && amount <= from {
        let (new_from, new_to) = result.expect("valid transfer must succeed");
        assert_eq!(new_from + new_to, from + to);
    }
}
```

The agent checks that the named `kani::cover!` goal is hit, then mutates the real `transfer` implementation (for example, flipping `<=` to `<` or dropping 1 from `new_to`) while keeping the harness fixed and confirms Kani rejects the mutant for the expected assertion.

For Lean 4 proofs, the skill applies the same discipline: build every module in scope, check `#print axioms` for `sorryAx` or unapproved axioms, replay with `leanchecker`, and compare frozen theorem statements against the baseline.

## Install

```bash
npx skills add https://github.com/gitRasheed/formal-verification-skill --skill formal-verification -g
```
