# The stranger cadence

The release's whole claim is that a stranger, given this repository and nothing else, can build
the crate and run its proofs from the README alone. An agent with no prior knowledge of the project runs that check on a
cadence, and the weekly `stranger cadence` job fails when the
last run is past 28 days.

What a run is:

1. Start from nothing: a fresh agent with no memory, instructions or other context about the project,
   on a clean stock Ubuntu host, cloning the repository from GitHub. It reads only what a stranger
   finds: this repository, the pages it links to, its public issues, crates.io and docs.rs.
2. Follow the README and nothing else: build, test, and run the proofs.
   The README must name the build and test commands (with any feature a test target needs), the
   bare-metal build with `rustup target add`, whether the crate has Kani harnesses (and, if so, the
   Kani install before the first `cargo kani` and how to run one harness), how long the proofs take
   and how to run one proof, what a passing run prints that looks alarming, how to run and revert
   one falsification patch, and how to check the minimum Rust version. Each one it lacks is a
   finding.
3. Note every place the README lied, omitted, or assumed. Those are findings against the README,
   not against the stranger.
4. Commit the agent's report unchanged as `docs/stranger-test-runs/YYYY-MM-DD.md`, record its date
   on the line below, and add a paragraph after that line that begins `Result of that run:`, states
   the outcome in a sentence and links the report. Each finding becomes an issue only when it
   gives a wrong result, is a security matter or blocks other work, and otherwise goes on the
   repository's cleanup issue, the one open issue titled `Cleanup: small findings` (open it if
   there is none). Report a vulnerability privately, as `SECURITY.md` says, never in a public
   issue; when the report describes one, record the date now, and commit and link the report only
   after a release carries the fix, or after the default branch does when the crate has no release.
   Link each public issue from that paragraph. The report sits in its own folder because the prose
   gates read `docs/*.md` only, and the standalone vocabulary and spelling checks skip
   `docs/stranger-test-runs/`; a report kept unchanged is not written to pass them.

Last run: 2026-12-22

Result of that run: the stranger built the crate, passed its 7 host tests and 1 doc-test, passed its five loom models and turned the one falsification patch red, after installing tools the README did not name. It found three statements the crate contradicts and thirteen gaps in its text. The full record is in [the run report](stranger-test-runs/2026-12-22.md). That copy rewords four lines of the original so that the spelling and standalone checks pass: line 16 replaces a project name in a quoted web search with "the name of another project", line 75 drops the folder from a file path, line 83 rewords a quoted `Name` header, and line 126 replaces a project name with "another project". Issues #4 to #19 record the findings as they stood at the commit the run used, and pull requests #21 and #22 have since fixed all sixteen: #4 an ordinary build resolves loom; #5 `SECURITY.md` claims Kani proofs the crate does not have; #6 the standard library comparison is false for two methods; #7 no Rust install or C linker prerequisite; #8 no `rustup target add` step; #9 no duration for the loom models; #10 no command to run one loom model; #11 no command to check the minimum Rust version; #12 the alarming loom output described in part and inaccurately; #13 the revert command can discard unrelated work; #14 the proof gate and Kani are not explained; #15 no dependency line or unpublished note; #16 the kernel is never identified; #17 `src/lib.rs` cites issue 2760, which does not exist in this repository; #18 `SECURITY.md` supported-versions text cannot apply before the first release; #19 `CONTRIBUTING.md` gives no local commands or hook instructions.
