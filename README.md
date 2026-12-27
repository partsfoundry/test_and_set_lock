# test_and_set_lock

[![check](https://github.com/partsfoundry/test_and_set_lock/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/partsfoundry/test_and_set_lock/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/partsfoundry/test_and_set_lock/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/partsfoundry/test_and_set_lock/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/partsfoundry/test_and_set_lock#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.88%2B-blue.svg)](https://github.com/partsfoundry/test_and_set_lock/blob/main/Cargo.toml)

A test-and-set spinlock for `no_std` code: one flag, taken with an Acquire compare-exchange and
released with a Release store, and a guard that hands out the data while it holds the flag. The
release store makes everything a holder wrote visible to the next holder, whose acquire reads it.
The source lets the loom model checker run the real lock, not a copy of it, under every
interleaving of two and three threads.

It is not fair: a waiter can lose every round. It is not reentrant: a second `lock` on the thread
that holds the lock spins forever. It does not poison: a panic while holding drops the guard, which
releases the lock and leaves the data as the panic left it. It does not mask interrupts; code that
takes the lock from an interrupt handler wraps it in a type that does. Its guard is `Send` when `T`
is, which the standard library's is not.

`SpinLock::new` is `const`, so a static can hold one. `lock` spins and `try_lock` tries once.
Compared with
[`std::sync::Mutex`](https://doc.rust-lang.org/std/sync/struct.Mutex.html), `Default` and `From<T>`
match: they make an unlocked lock holding `T::default()` or `T`. `get_mut` and `into_inner` differ in
their return types: `&mut T` and `T` rather than a
[`LockResult`](https://doc.rust-lang.org/std/sync/type.LockResult.html), because the lock does not
poison. `Debug` also differs: it prints `SpinLock { data: 7 }`, or
`SpinLock { data: <locked> }` while held, where
[`std::sync::Mutex`](https://doc.rust-lang.org/std/sync/struct.Mutex.html) prints
`Mutex { data: 7, poisoned: false, .. }`. The lock can hold an unsized `T`.

## EXAMPLES

The crate is not published: `Cargo.toml` sets `publish = false`, and there is no release or tag.
Depend on a commit of `main` by revision; the revision here is a commit on `main`:

```toml
[dependencies]
test_and_set_lock = { git = "https://github.com/partsfoundry/test_and_set_lock", rev = "a70da7a832b2e3f93b13030d016c410df52f7cf9" }
```

```rust
use test_and_set_lock::SpinLock;

static HITS: SpinLock<u32> = SpinLock::new(0);

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let other = std::thread::spawn(|| *HITS.lock() += 1);
    *HITS.lock() += 1;
    other.join().map_err(|_| "the worker panicked")?;
    assert_eq!(*HITS.lock(), 2);
    Ok(())
}
```

## What is proven

There are no Kani harnesses. Five loom models run the crate's own lock:

- Two threads each take the lock once and increment a counter inside it: the lock loses neither
  update, and every access to the data carries a happens-before edge against every other.
- The same with three threads, at most one preemption per execution (see BUGS).
- A held lock refuses `try_lock`, and a refused `try_lock` leaves the holder holding.
- A write made outside the lock before the release is visible to the next holder.
- The same model with the release store made Relaxed fails, as it must. That model passes only when
  loom reports the race, so it shows the check can fire.

The proof gate is the `proofs` workflow in `.github/workflows/proofs.yml`, which GitHub Actions
runs on every pull request and push to `main`; the proofs badge at the top links to its runs. It
calls the shared `proofs` workflow of `partsfoundry/crate-workflows` at the commit this repository
pins. Its kani job installs Kani and runs `cargo kani`; no `cargo kani` command checks this crate,
because it has no Kani harnesses (`cargo kani` prints `No proof harnesses (functions with #[kani::proof]) were found to verify.` and exits 0). Its falsify job checks Kani falsification
records, of which this crate has none. Its loom job runs the five models under `--cfg loom` and
replays the one falsification patch; the commands below run both by hand.

Loom checks the ordering of every access to the data, which is exclusion and publication in one
property. It does not check that two accesses never overlap in time, because the guard's pointer
leaves loom's closure, a pattern loom's documentation says it cannot track for duration. Loom runs
one thread at a time, so for this lock the ordering check is the whole claim.

Loom models the C11 memory model, not aarch64, riscv64 or x86_64. A clean run is not a proof about
the silicon.

## Prerequisites

On Ubuntu, install `curl` and a C toolchain:

```sh
sudo apt-get update
sudo apt-get install curl build-essential
```

The host tests link through the C compiler `cc`. The bare-metal builds need no C toolchain.

Install Rust with rustup, then put `cargo` on the `PATH` of the current shell:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
```

## Building and testing

Before the bare-metal builds, add the three targets:

```sh
rustup target add x86_64-unknown-none aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf
```

```sh
cargo test                                            # the host tests and the doc-tests
cargo build --lib --target x86_64-unknown-none
cargo build --lib --target aarch64-unknown-none-softfloat
cargo build --lib --target riscv64imac-unknown-none-elf
RUSTFLAGS="--cfg loom" cargo test --release --lib     # the five loom models
```

Cargo must resolve loom's tree for an ordinary build, because resolution covers every target table,
but only a run that sets `--cfg loom` compiles any of it. A consumer's `Cargo.lock` therefore lists
loom, about thirty packages, which is why a lockfile beside this crate is large for a crate with no
dependencies. `--release` is for speed only; the models do not depend on it.

Run one model with `RUSTFLAGS="--cfg loom" cargo test --release --lib <name> -- --exact`, where
`<name>` is one of:

- `interleavings::two_takers_are_exclusive_and_ordered`
- `interleavings::three_takers_are_exclusive_and_ordered`
- `interleavings::try_lock_refuses_while_another_guard_holds`
- `interleavings::a_release_publishes_what_the_holder_wrote_before_it`
- `interleavings::a_relaxed_release_publishes_nothing`

The loom models took 15.2 s from an empty target directory on a machine with 80 logical processors;
the tests themselves reported `finished in 0.02s`.

The proof gate replays the recorded patch that weakens the acquire side and requires
`interleavings::two_takers_are_exclusive_and_ordered` to fail. Run it by hand:

```sh
patch -p1 --no-backup-if-mismatch < falsifications/interleavings.two_takers_are_exclusive_and_ordered.patch
RUSTFLAGS="--cfg loom" cargo test --release --lib interleavings::two_takers_are_exclusive_and_ordered -- --exact
patch -R -p1 --no-backup-if-mismatch < falsifications/interleavings.two_takers_are_exclusive_and_ordered.patch
```

The patched command exits 101. Its expected failure line is:

```text
Causality violation: Concurrent read and write accesses.
```

Its result line carries `1 failed` (`test result: FAILED. 0 passed; 1 failed; 0 ignored; 0
measured; 4 filtered out; finished in 0.00s`), and its last line is:

```text
error: test failed, to rerun pass `--lib`
```

A passing loom run prints
`test interleavings::a_relaxed_release_publishes_nothing - should panic ... ok`; that model passes
only when loom reports the race.

## BUGS

- No fairness, no poisoning, no reentrancy, as above.
- `force_unlock` is outside the models: it breaks a lock whose holder will never release it, which
  is a broken invariant by construction.
- The three-taker model bounds its preemptions at one. At two, loom stops at its branch limit on an
  execution in which two waiters yield to each other while the holder never runs; that is loom's
  limit on spin-wait loops, not a fault in the lock.
- Before the first tag, the lock needs a bare-metal litmus run on real aarch64 and riscv64
  hardware, not QEMU's Tiny Code Generator (TCG) emulation; loom checks C11 only.

## Minimum Rust version

Rust 1.88. Install it and add the three bare-metal targets to it:

```sh
rustup toolchain install 1.88 --profile minimal
rustup target add --toolchain 1.88 x86_64-unknown-none aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf
cargo +1.88 test
cargo +1.88 build --lib --target x86_64-unknown-none
cargo +1.88 build --lib --target aarch64-unknown-none-softfloat
cargo +1.88 build --lib --target riscv64imac-unknown-none-elf
```

## License

Licensed under either of MIT (LICENSE-MIT) or Apache-2.0 (LICENSE-APACHE), at your option.
