<!--
SPDX-FileCopyrightText: 2026 njutest contributors
SPDX-License-Identifier: MIT OR Apache-2.0
-->

# Development

**Status: implemented.** Every gate, task, and tool named here exists; the catalog near the end says which milestone each arrived in.

This document describes the infrastructure for working on njutest and rust-mutants themselves.
The other pages under `docs/` describe the tools;
this one describes the tests, gates, and diagnostics that hold them to their contracts.
Setup, pull request rules, and source conventions live in [CONTRIBUTING.md](../CONTRIBUTING.md).

Developer infrastructure comes first.
Every milestone of the [roadmap](roadmap.md) carries its tests, traces, gates, and diagnostics as completion criteria, and speed never wins over them.

## TDD protocol

Development is test-driven, in three steps of one change:

1. **Red.** Write the test against the behaviour, not the implementation, and watch it fail for the stated reason.
   Paste that output in the pull request.
   A test that passes before the change is not evidence.
2. **Green.** Make it pass with the smallest change that is honest about the contract.
   Fail-closed behaviour is part of the contract, not an error path to add later.
3. **Refactor.** Remove the duplication the change introduced, with the suite green throughout.

Evidence is doubled where it can be: a pure function has unit tests and a property test; a boundary (a subprocess, the filesystem, cargo) has a test against a fixture project; a contract (JSON, a command line, an exit code, a trace) has a golden.
Release verification mutation-tests the suite with cargo-mutants and the engine's own dogfood workflow.
A survivor is a test to write or an acceptance to record with a reason.

## Gates

`mise run check` runs the routine local gates, the ones that answer quickest first.
`mise run check:full` adds the platform checks and release verification tasks, including coverage, Kani, Miri, fuzzing, and mutation testing.
Proof campaigns run on request and during release verification, without blocking the push check.
That is not the order CI runs them in, because CI runs the jobs at once and waits for all of them while a person waits for each in turn: formatting answers in seconds, `lint` — clippy, rustdoc, the repository gates, the fuzz crate's own type check, spelling, TOML, workflows — in tens of them, and the suite in minutes.

It is also what the pre-push hook runs, through `cargo xtask pre-push` (`xtask/src/prepush.rs`).
The hook refuses a ref whose object is not the checked-out `HEAD`, and an update of an existing remote ref unless its old commit is present locally and is an ancestor of that `HEAD`.
It then checks the object out into the repository's one gate tree and checks that tree again afterwards.
Adjacent edits, ignored local files, and a mistaken non-fast-forward command therefore cannot become inputs to an answer attributed to the commit going out.
How that tree is shared between worktrees and sessions is [One machine, several sessions](#one-machine-several-sessions).
Pull requests run the Linux gate described in [CI usage](ci.md); platform suites, coverage, proofs, and the action smoke tests run during candidate verification.
`xtask/tests/tasks.rs` holds the correspondence between hosted jobs and their local entrypoints or hosted boundaries.

The `manual-variant-list` rule refuses a list naming every variant of a set this repository closes, wherever it is written.
A closed fieldless enum derives `njutest_macros::AllVariants`, and its compiler-generated `ALL` changes length and contents with the variants, so adding one cannot leave a ledger silently partial.
The rule reads an array or a comma-separated macro body anywhere in the tree, tests included, and looks through what a list puts around each element: a generator's `Just(...)`, a screen's `.as_str()`, a table's `&`.
None of those changes which set the list is over.

Where the variants carry data, no derive can invent a specimen, and the list stays.
What must stand beside it, in the same body, is a `match` over the same set with every arm named and doing nothing.
That match decides nothing; what it does is make the compiler refuse the function the day somebody adds a variant, which is the only thing that sends them to the one place a specimen has to be written.
A list over a set declared `#[non_exhaustive]` is not asked for, because no match of it can be exhaustive either — and a type that publishes a whole list while saying the list is open is already `open-and-closed`.

Among them, `cargo xtask all` is this repository's own:

| Gate | Refuses |
| --- | --- |
| `lints` | `allow-attribute`: an `#[allow]` anywhere in the repository, tests included. `owned-trait-object`: any owned or ownership-ambiguous type argument containing `dyn Trait`; only a direct borrowed `&dyn Trait` is accepted. Closed implementations use an enum and open ones a generic parameter. `trait-object-alias` and `owned-pointer-alias`: aliases and renamed imports may not hide either side of that ownership from a different source file. `derived-enum-default`: `#[derive(Default)]` or `#[default]` on an enum, including qualified and conditional forms. `semantic-default`: a manual `Default` implementation outside the exact file-and-type allowlist of configuration, UI, and neutral containers; execution, evidence, report, and wire states use named constructors so `..Default::default()` cannot invent a conclusion and a new variant cannot leave old policy compiling silently. `default-derive-alias`: `Default` may not be renamed around those checks. `deserialize-derive-alias`: `Deserialize` may not be renamed or re-exported under a name a different file can use to escape the input-shape rules. `unit-domain-conversion`: `From<()>` may not turn the absence of a value into a domain state; unit aliases, renamed `From`, and macro-token forms are closed at their declaration, while a meaningful state is a named constructor. `glob-import`: a `*` import except from a module explicitly named `prelude`; qualified and grouped imports are inspected by their supplying module. `string-error`: a `Result` that has already flattened its error into `String` or `&str`; variants stay typed until the output boundary. `unit-error`: a `Result` whose error is `()`; a closed error enum keeps the failure exhaustively distinguishable. `string-alias` and `result-alias`: neither half may be hidden from another source file by an alias or renamed import. `discarded-result`: neither `Result::ok`, `filter_map(Result::ok)`, `Result::into_iter`, an error-ignoring fallback closure, nor an iterator `flatten` may turn a failure into absence or an unrelated fallback. Compiler-resolved Clippy policy additionally rejects `Result::ok`, `Result::unwrap_or`, `Result::unwrap_or_default`, `Result::map_or`, `Result::map_or_else`, `Result::or`, and `Result::or_else`; use an exhaustive match so the error policy is explicit and type-checked. `dropped-computation`: `drop` may end one named value's lifetime, but cannot compute and discard a call, method, or expression; renaming `drop` is rejected at the declaration so another file cannot hide the call. `ignored-computation`: neither `let _ = call()` nor an underscore-prefixed binding may silence unused and must-use diagnostics for a call, method, or macro; a RAII value has a semantic name and an explicit `drop`. `open-deserialization`: a map-shaped owned deserializer must deny unknown fields, and current owned report, trace, and wire inputs may not use input-side `flatten`, `other`, `untagged`, `default`, or `alias`. A foreign protocol has one structural exception: an exact private `#[serde(flatten)] external_fields: BTreeMap<String, serde_json::Value>` field in the gate's narrow semantic boundary, which retains additions instead of ignoring them. `direct-json-input`: direct `serde_json` readers and `Deserializer` aliases are forbidden in production, tests, examples, fuzz targets, and macro tokens; every input passes through an exact `strictjson` module that rejects duplicate keys before typed conversion, so a last-key-wins oracle cannot certify different bytes. `opaque-macro-syntax`: a repository macro may not assemble a checked derive, serde option, or `cfg_attr` from tokens the source gate cannot parse; an unknown generated shape is a refusal, not evidence that the prohibited shape is absent. `comment`: a comment that is not documentation, the licence header, or a `rust-mutants:` annotation the engine reads. `unbounded-removal`: a recursive removal inside a loop, which `rust_mutants::reclaim` does with a budget and an account of what is still there, and `njutest_devkit::temporary` with a bounded attempt count, a delay that grows between attempts, and a leftover that names its owner rather than going quietly. `raw-tree-removal`: a recursive removal anywhere in shipped crate code but `rust_mutants::tempowner` and `njutest_devkit::temporary`, whose `remove_tree` gives the owner back the access a panicking test took from a directory before giving up; a plain removal stopped there and left the next run a half-removed scratch it could not reuse. `raw-read`: a module that reads evidence — today `crates/njutest/src/concurrency/` — touching the filesystem itself: a `std::fs` path or import, `File`, or asking a path or an entry whether it exists, what it is, or what it holds. It asks `crate::observe`, which decides once what a failure to look means: nothing there, something there that could not be read, or the process running out of descriptors or memory, which is an error and never a fact about the path. Each reader deciding that at its own call site is how a lock file beside the build profiles became a directory that could not be read, and how running out of descriptors became an unread file. `raw-tree-walk`: a gate in `xtask/src` listing a directory itself — `read_dir`, `WalkDir` or an import of `walkdir` — rather than through `crate::repository`, which reads the repository as what git lists and any other directory as what it holds. A gate that walked the tree read what a build, a run or a report left beside it: generated sources under a `target` directory counted as production code, and a build another push was running in the shared gate tree removed a file mid-walk and failed the gate for a reason that was no finding. `lone-temporary-variable`: a child given its temporary directory in one of `TMPDIR`, `TMP`, and `TEMP`; `std::env::temp_dir` reads `TMP` and `TEMP` on Windows and `TMPDIR` elsewhere, so the child kept writing into the parent's directory on the other platform, which is how a Windows run left build caches in the directory `cargo xtask tidy` watches. A test names all three through `njutest_devkit::paths::temporary_directory`. `error-name`: a type that implements `std::error::Error`, by `derive(Error)` under any name it was imported as or by a hand-written `impl Error for`, whose name does not end in `Error`, or is only `Error`. A reader meets an error by the name a `?` or a match arm gives it, and `GateFailure`, `Contradiction` or `Unmade` said neither that it was one nor which. `raw-environment`: an environment held as a pair of `OsString`s, as a type anywhere outside `crates/rust-mutants/src/vars.rs`, `xtask/src/environment.rs` and the test support the engine cannot be a dependency of (`crates/njutest-devkit/`). An environment is `rust_mutants::vars::Variables`, which reads, changes, selects by prefix and digests a name only under the platform's rule (`vars::Spelling`: byte for byte on Unix, without regard to ASCII case on Windows) and holds each variable once, the first spelling of a repeated name being the one `getenv` reads; pairs let every reader compare names its own way, and four compared them by bytes where Windows takes any case. xtask cannot depend on the engine, so it reads its environment through `xtask::environment::Environment`, whose `Spelling` answers every row of `crates/rust-mutants/tests/testdata/spelling.tsv` as the engine's does, each held to that table by a law; before it, xtask compared a lane's directory, the `GIT_*` variables it keeps from git, and the variables a remembered pass answers for by bytes. `raw-git`: git started as the user configured it — `Command::new("git")`, `OsString::from("git")`, `OsStr::new("git")`, a `Spec::new` whose argument vector starts with `git`, or `git` handed to a function or method of the same file that starts the program a parameter names, as the pre-push gate's `self.command("git")` was — outside the three doors that say `core.fsmonitor=false` and `core.untrackedCache=false`: `rust_mutants::git` in shipped code, `njutest_devkit::repo::git` in a test, and `xtask::repository::git` in a gate, besides the doctor, which asks git only its version. A monitor that has not seen a write yet says nothing changed, and git then lists what the daemon believes rather than the tree; this machine sets `core.fsmonitor=true`, and a change set came back empty with its file plainly edited, and the pre-push gate let a push through whose isolated check had changed the tree. `raw-procfs`: a string, byte-string or C-string literal, in code or among the tokens a macro is handed, that names `/proc` or a path beneath it — `/proc/{pid}/stat`, `/proc/self/cwd`, or the bare `/proc` a listing starts from and joins a process onto, however its separators and dot segments fall — anywhere outside `crates/njutest-process`, tests and gates included. A query about a process by its id races that process's end, and `/proc` answers the race as `ENOENT` before the open and as `ESRCH` on the read; every reader outside the process crate knew only the first, so a process reaped mid-read became a failed census of escaped producers in the engine and an unreadable start rather than an absent one in the temporary-tree owner's lock, which counts an unreadable holder as alive, and in the lanes. `njutest_process::procfs` lists the processes and reads a process's stat, owner and working directory, each as `Asked::Answered` or `Asked::Gone`, so the race has one reading and a call site matches it rather than deciding it again. The kernel settings under `/proc/sys` name no process and are not refused. `raw-stamp`: a file's stamp that can say the file is unchanged without asking whether it had settled — a type that implements `njutest_fixture_tree::settled::Stamp` and derives or implements `PartialEq` or `Eq`, under any path or `cfg_attr` — and a file's change time (`ctime`, `ctime_nsec`, `st_ctime`, `st_ctime_nsec`, `ChangeTime`) read, called, named in a path or handed to a macro in a file that implements no `settled::Stamp`, besides the engine's Windows FFI in `crates/rust-mutants/src/capdir/windows.rs`, which reads it for the engine's stamp. A rewrite of the same length within one tick of the filesystem's clock leaves every field of a stamp equal, and Linux dates writes from a coarse clock, so a memo keyed by plain equality handed back the identity of bytes that were gone: the toolchain identity memo and its published record, the loader-input reuse, the loader image classification and the devkit's reproducibility witness each did on the Linux build host. `settled::Taken` holds a stamp with the moment the clock read just before it was taken, and `Taken::holds` reuses only a stamp whose newest time was older than that moment by more than `settled::GRANULARITY`; `settled::Stamp::same` takes a `settled::Comparing` only `Taken` can make, so the comparison has no other door ([ADR 0019](adr/0019-the-engine-owns-the-compiled-build-cache.md)). `wide-record-integer`: a field of a type that derives `Serialize` or `Deserialize`, directly or under `cfg_attr`, whose type names `u128`, `i128`, `NonZeroU128`, `NonZeroI128`, or an alias the same file declares for one. serde_json writes such an integer as the number it is, and every `strictjson` reader goes through `serde_json::Value`, which holds a number past 64 bits only as a float, so the record does not read back. The engine's toolchain stamp held a Windows file identity, which ReFS makes 128 bits wide, and on that filesystem no toolchain identity or observation it published was ever read back, while every run on a filesystem whose identities fit 64 bits read its record back and said nothing. The type is refused rather than the value: a record holds such an integer as `rust_mutants::wide::Wide`, its decimal digits in a string, which reads back exactly on every platform ([ADR 0019](adr/0019-the-engine-owns-the-compiled-build-cache.md)). `raw-environment-clear`: `Command::env_clear` called, named as a path or handed to a macro in a file under a `tests` directory. A binary the coverage job instrumented and told nothing about its profile writes `default_<signature>_<pid>.profraw` into the directory it runs in, and a test's nested process runs in the tree under test: each shard of a sharded run left one in the fixture, so the second shard measured a different workspace from the first and the merge refused the two as two repositories. `njutest_devkit::paths::clear_environment` clears the environment and tells the process again to throw its profile away, so a test composes a nested environment through it; the devkit, the products and the gates compose the environments they hand programs they do not instrument, and are outside the rule. `bare-shell`: a program named `sh` outside code compiled only for Unix. A POSIX shell is on every Unix and on no Windows search path this repository can count on, so a test starts its shell through `njutest_devkit::paths::posix_sh()`, which finds one on the path or beside Git for Windows and otherwise says what to install, and code that names `sh` for itself carries `#[cfg(unix)]`; a runtime `cfg!(unix)` does not count, because the program is still named on a platform that has none. Eleven runner laws once read a missing shell as an empty output, which reported the test failing where the machine lacked a tool. `raw-lexing`: Rust text read into tokens outside `rust_mutants::parsing` in a crate's sources, build script, benches or examples — `parse_str`, `parse_file`, a `TokenStream` or `Literal` `from_str`, a `.parse::<T>()` or `str::parse::<T>` of a type not on the list of non-Rust types, a `str::parse` or a macro argument's `.parse()` that names no type, `LitStr::parse`, `parse_with`, `LitInt::new`, `quote!` — named, called, imported, imported under another name or aliased with `type`, passed as a value, or written inside another macro's arguments. Text lexed on a thread stays in proc-macro2's map as long as the thread lives and wraps every location past 4 GiB, so the reader lends a `Parsing` only on a thread that ends with it; the macros crate, the devkit and code compiled only for tests are outside the rule. Clippy's `disallowed-methods` and `disallowed-macros` refuse the `syn` functions and `quote!` everywhere, tests and gates included, but through three named doors: `njutest_devkit::lexed`, xtask's `lexed` and the macros crate. `perishable-handle`: a command or a record built with an identity in it, which the next edit re-mints. `loose-layout`: a layout decided anywhere but in the configuration — a test joining an exported constant that spells a directory structure, or any file spelling a path under a directory a `DEFAULT_*_DIRECTORY` names. The default lives in its own `config.rs`; everybody else asks the type that owns the layout. `hand-painted`: a terminal escape put together anywhere but `rust-mutants::telling`, which is the one module in the workspace that turns a style into bytes. A surface asks for what a thing *is* — `Style::Gap`, `Style::Command` — and never for a colour, because two modules that each named their own drew the same timed-out mutation amber in one place and green in another ([ADR 0023](adr/0023-a-run-may-not-conclude-from-how-it-measured.md)). Reading an escape in order to skip it is not putting one together, so measuring how wide a painted line is stays where it is. `wildcard-over-our-own`: a catch-all arm in a match over a set this repository closes, ratcheted against `xtask/wildcard_allowlist.txt`, which may shrink and never grow. A waiver is named `<file>::<item> over <Enum>, <n> arm(s)` and never by a line number: a number says where a catch-all sits and nothing about what it absorbs, so changing the arm above one moved its waiver onto a different closed set with no diff for anybody to read, and the gate stayed green when that was tried. The three parts change exactly when what is being waived changes, and moving the code, renaming a binding or reformatting a body changes none of them. The arm count is in the name because several arms absorbing one set in one item are one claim and one more is a claim nobody read. A name the tree no longer stands is refused, and the refusal says whether the catch-all went away or changed which set it is over, because a reader does a different thing about each. The gate reads the arms rather than the scrutinee — an arm spelling `Decision::Tests` says what is being matched without anything being resolved — and it collects every enum the workspace declares first, so a foreign one keeps its catch-all: the values of `syn::Expr` are not ours to list, and an arm standing for the rest is the handling rather than a default. `open-and-closed`: a type that publishes `ALL`, `every`, `variants`, a fixed `[Self; N]`, or a total inherent match while also carrying `#[non_exhaustive]`. One file cannot hold both promises. `#[non_exhaustive]` belongs on a truly extensible error or protocol where no exhaustive list is published. `foreign-remainder`: a struct literal of a type another crate owns whose remainder is that type's own `default()`. The fields nobody names are then answered by whoever owns the type, so a field they add next arrives here already decided, in a release that still compiles and in a diff nobody on this side reads; `njutest` took every engine switch that way, and a build a person had configured could have changed under them without a line changing here. Build the whole value once in this crate, naming every field — `njutest`'s `assure::engine::switches` is the shape — and let the call sites take their remainder from that, which makes a new engine field an `error[E0063]` at the one place somebody has to answer it. A remainder from a value this crate computed is not refused, and code that measures rather than ships — `tests/`, `benches/`, `examples/` — is outside the rule, because taking somebody's defaults answers no question wrongly when it asks none of them. `claim-after-release`: a `tempowner` claim (`claim`, `claim_as`, `claim_cache`, `claim_cache_of`, however imported or renamed, in code or among the expressions a macro is handed) written after a `release()` in the body of the same function, anywhere but an integration suite of the claim protocol itself. Letting a held directory go and claiming it again leaves a moment nobody holds it: a sweep that cannot read a marker probes the lock, a watcher waits for the release, another run claims, and whichever takes the lock then turns the second claim into a refusal, while a collector reads the released scratch as abandoned. The engine published each source graph that way and a run failed with `RM5006`, "already owned by another process", when a watcher waiting on the lock took it in between. `Owner::release_as_cache` writes the cache declaration before the lock closes, so a directory changes what it is declared to be under the claim that holds it |
| `devgates` | a seam the ledger `xtask/seam_allowlist.txt` does not name, and a ledger line the tree no longer has: `static mut`, a `static` with interior mutability, `thread_local!`, `#[cfg(test)]` outside a `mod tests`, a read of the process environment or an exit outside `main.rs`, an import of test support from production code ([ADR 0001](adr/0001-seam-policy.md)) |
| `deps` | an internal dependency in the wrong direction ([ADR 0012](adr/0012-one-workspace-two-products.md)); a direct dependency on `anyhow`/`eyre`/`color-eyre`/`miette` that erases typed error variants behind downcasts; or a direct dependency on `async-trait`/`async-recursion`/`typetag`. Those procedural macros can introduce owned trait objects only after the source gate has inspected their input. Cargo metadata reports the canonical package name even when a manifest renames it, so an alias cannot conceal one |
| `fixtures` | a fixture project without a `[workspace]` table, a committed `Cargo.lock`, the SPDX header, or with a dependency that is not a path inside itself |
| `tracked` | a committed path under a directory named `target`, which is build output: the next build writes it again, and `git add -A` picked up 196 files of trybuild's output from a crate-level `target/` that `.gitignore`, anchored at the root, did not name. `.gitignore` now names every `target/`, and the gate refuses a force-added one too. It reads what git tracks, so it runs git with every variable that could point it at another repository removed, and it finds three planted build outputs and passes three lookalikes before its silence about the tree is believed |
| `skipped` | a name in `.rust-mutants.toml`'s `[execution] skip_targets` that no member of the workspace declares. The engine refuses one with `RM5004` when a run starts, which is after the rename that made it stale has landed; `xtask/test/gates` stayed in the file after the target became `xtask/test/toolchain_gates`, and every measurement of this repository refused to start. It names targets from cargo's metadata the way the engine does, `package/kind/name`, and refuses a planted unknown name and finds a target of every member before its silence is believed |
| `release-check` | a workspace version that disagrees with the release manifest, or a member that does not inherit it |
| `milestones` | a milestone-shaped reference in the book that has no unique row in the roadmap |
| `adrs` | a file under `docs/adr/` not named `NNNN-slug.md`, two decision records of one number, a heading that does not carry its own number, a record the book lists under another number, twice, or not at all, and a name of a decision record, anywhere in the tree, that no record has |
| `surfaces` | a workspace crate that does not declare its Rust visibility as `public`, `incidental`, or `test-support`; an incidental crate absent from the actual `surface-*` binary targets; a harness binary that names no incidental crate; publishable test apparatus |
| `reached` | a public function of a crate whose surface is `incidental` that a test names and nothing shipping does, ratcheted against `xtask/reached_ceiling.txt`. A capability with a test is a capability somebody believed shipped ([ADR 0023](adr/0023-a-run-may-not-conclude-from-how-it-measured.md)): `Interposer::during()` had a test, passed it, and production never called it, so the test was evidence about a function nothing used. Where a crate's surface is an API the rule says nothing, because a function with no caller here is what an API is for; where it is public only because Rust needed it to be, a function only a test reaches is a function nothing reaches. Anything a `cfg` puts behind a test is test support and outside the rule, `cfg(feature = "testkit")` included — reading only `cfg(test)` reported sixteen of those, which was the gate believing its own omission |
| `claims` | a claim of `.rust-mutants.toml` that names nothing, not as many mutations as it says, or a line its mutation is no longer on, which a run would only find after it had measured everything else; a line is what a reader goes to, so a claim holding a stale one says something that is not so even while it still names one mutation. It asks `rust-mutants list --claims`, the engine's own locator, rather than a second matcher, so the gate and a run cannot read a claim differently, and it first plants three claims in `fixtures/fixture-simple` and requires the one naming nothing and the one holding a stale line to be refused, and the one naming its mutation to pass, before its silence about the repository is believed. It builds the engine once, as a release ships it, and starts that executable itself rather than through `cargo run`, which would put cargo's build output on the engine's loader search path; the suite hands it the suite's own build instead, so its test compiles nothing the suite did not |

The `implicit-scalar-erasure` lint keeps scalar and domain newtypes nominal:
they may not implement or rename `Deref`, `AsRef`, `Borrow`, `Into`, or a representation-side `From` into strings and paths.
Representation boundaries use an explicit `as_str`, `as_path`, or `into_inner`, so generic coercion cannot erase the distinction the type exists to enforce.

The `lossy-text` lint rejects `String::from_utf8_lossy` and `OsStr::to_string_lossy` everywhere, including tests, examples, fuzz targets,
renamed imports, and macro tokens.
Identity, evidence, protocol, path, and test-oracle code decodes exactly and retains failure as a typed result.
A human-only boundary may display a platform path or losslessly escape invalid bytes, but it may not replace two different inputs with the same invented Unicode text.

The `forgotten-value` lint rejects `mem::forget` and `ManuallyDrop`, including renamed imports, macro tokens, and code compiled only under another `cfg`.
Proof harnesses run the same destructors as shipped code: suppressing a destructor only for Kani would establish a theorem about weaker ownership semantics than the program has.
An intentional ownership transfer is a named owner or state transition, not a value silently made immortal.

Every production Kani harness has a ceiling in its entry of the harness table in `xtask/src/kaniaudit.rs`: the most program steps CBMC may unfold it into, which the audit of every export holds (`XT4006`).
It is a count, which no load moves, set at the measured size times 1.1 rounded up to two significant figures, and a harness added to the table cannot compile without one.
The decision crate's added laws hold answered stops and group stops over their closed enums, the step machine over its states and allowances, and stall watches over every valid `Duration`.
The number law holds every canonical `i32` spelling, the stop-name law every named protocol check and every status, and the shape law the opener words with an ASCII separator and every eight-byte ASCII identifier.
The text laws do not claim that a bounded search holds arbitrary-length text; the parser and instrumenter retain their ordinary tests and sealed mutation receipts.
It exists because a law pays for every field of what it builds: the ledger's duration law built two whole execution records, a decline payload added to that record took it from 1,855,715 to 2,135,073 steps, and the SAT instance that followed ran a 16 GB runner out of memory.
A law whose subject carries data it does not reason about runs on a stand-in the law's type admits (the ledger's `Attempt`), passes its subject through `plain`, which demands `Copy`, and leaves the real record's side of the seam to an ordinary test.

The `fabricated-overflow` lint applies to report, accounting, identity, cache,
key, offset, and count code.
It rejects saturating arithmetic and numeric `unwrap_or(0)` / `unwrap_or(MAX)` fallbacks, including renamed and macro-hidden forms.
Those boundaries must use checked arithmetic and keep overflow in a typed result; deliberately saturating presentation geometry lives behind a separately named UI helper outside the persisted domain.

The `wrapping-counter` lint rejects `fetch_add`, `fetch_sub`, and `wrapping_*` through direct, qualified, renamed, and macro-token forms.
Atomic counters use `fetch_update` with checked arithmetic and retain exhaustion as typed or sticky state, so release-mode wraparound cannot impersonate an earlier event.

The `defaulted-absence` lint holds audit readers and the engine's `crates/rust-mutants/src/` to explicit absence decisions.
An unread item's body digest and an unverified target's test count are nullable evidence, never invented empty-body digests or counts of one.
Missing mutation positions, catalog attribution, judgement attribution, phase durations and listed targets are named refusals.
A compilation cannot add cargo variables unless the toolchain was given an explicit environment.

The `unchecked-cast` lint covers platform source that the host compiler cannot type-check: the modules `unsafe-outside-ffi` names.
Integer and pointer `as` casts are refused there, including macro tokens; conversions use `TryFrom` or preserve the exact FFI pointer type so an unrepresentable value retains a failure branch on every target.

The `unowned-spawn`, `unbounded-channel`, and `poison-recovery` lints keep concurrency policy in types rather than cleanup conventions.
A raw thread or child may only be constructed inside the exact owner that joins or reaps it;
queues have a finite capacity and an explicit full/disconnect policy; and a panic-interrupted lock remains a typed sticky failure rather than being reclassified with `PoisonError::into_inner` or `clear_poison`.
Renamed imports,
qualified calls, macro bodies, and code excluded by the host's `cfg` are subject to the same rules.
`raw-group-signal` confines native process signals to the shared `njutest-process` Unix and Windows owners.
Consumers stop the typed `GroupChild` or its retained generation capability.
Audit-token and pidfd signals obey the same boundary as ordinary group signals.
`stop_group` takes no id: it takes the `Leader` that only a `GroupChild` hands out, and only until it has reaped its child, so a group stop cannot be asked of an id the kernel may have given to somebody else.
What the kernel answers a group signal is one question wherever it is asked.
The rule reads what code does with a name rather than how the name is spelled, in every file the gate reads — build scripts, fuzz targets, examples, benchmarks, compiler surfaces and modules under `src/tests` included — except a crate's own suites and what is compiled only for tests.
A module's signalling function, an import of one, a foreign declaration or `link_name`, a system call by its number, an assembly block, and a program started by any path (`/usr/bin/pkill`, `TASKKILL.EXE`), handed to a wrapper such as `sudo` or `timeout`, or written into a script a shell is given after `-c`, `/C` or `-Command`, are each the same signal.
A signalling method is judged by its receiver: the child's own `kill`, which knows whether it has reaped, and a method of a type the same file implements are taken; a receiver of any other type, or one the file never types, is refused.
A binding, a field or a string that only spells `kill` is none.
On macOS `EPERM` can mean a group whose members have ended while its leader waits to be reaped, or one with a protected descendant the runner cannot signal; the runner distinguishes these by checking the other members and classifies the stop as whole-group or leader-only reach accordingly.

`raw-process-end` keeps the reading of how a process ended in one place for the assurance phases: code under `crates/njutest/src/assure/` asks `assure::ended::ProcessEnd`, never a run's `succeeded`, `timed_out` or `conventional_exit_code`, whether by method, by path, or inside a macro.
Each of those answers one question and leaves every other ending to whoever forgot it, which is how a cancelled interpreter run was reported as a toolchain with no interpreter; `ProcessEnd` sorts every ending at once, so a stop is the run interrupted and a clock or a signal is no answer about the suite.

`defaulted-absence` keeps an audit reader, and the runner and engine code that decides what a run established, from answering for what its input left out: in `proofaudit`, `engineaudit`, `route`, `wire`, `drift`, `crashes`, `faults`, `knobs` and `concurrency`, in njutest's `assure` and `report` modules, in the engine's `crates/rust-mutants/src/`, in the sealed host's `crates/rust-mutants-sealed/src/`, and in the command line's `crates/rust-mutants-cli/src/`, a call of `unwrap_or`, `unwrap_or_default`, `unwrap_or_else`, `map_or` or `map_or_else`, by method, by path, or inside a macro, is refused outside code compiled only for tests.
In the engine it found an unread item body digested as one of empty bytes, which made two unread bodies one (`ItemEvidence::body_digest` is now `Option`), and a target whose baseline never ran counted as one test (`targets[].tests` is now `Option`); each absence is matched and named where it is decided.
In the runner the same rule found a report row given the position 1:1 where the engine could not place a mutation, and a repair question about a mutation with an empty path and line 0; each is now a run invariant the run refuses (`UnplacedMutation`, `UnrowedFinding`), and every other absence there is matched and named where it is decided.
In the sealed host every absence is matched where it is decided, and a tree the filesystem does not hold, which two walks up a tree read as one of no nodes, and one of them as holding the node it started from, is refused as a descriptor that names nothing, `EBADF`, as reading any node of it is.
In the command line it found a claim read as `survived` where `[[mutation.expect]]` wrote an outcome that is not one, and as naming any original where it wrote none, which `Expect::expectation` now refuses to make (the configuration refuses both first); a dry run that printed `path:0`, and let a line filter pass over, a mutation the session cannot place, which now refuses (`UnplacedMutation`); and a stream that wrote a phase's end as taking 0 ms where the event carried no duration, which now ends the stream with the summary's own refusal (`MissingPhaseDuration`).
A value supplied where the record gave none reads a record that lacks what the audit checks as one that says zero or nothing, and passes it; the reader instead reads the field its producer's schema requires and refuses the input without it, or matches on the absence and says what it means, which is a layer left `unaudited` naming what was absent and where, or a record that is not the shape a run writes.
There is no ceiling: the count is none in every reader, and the planted shapes in `xtask/sentinels/lints/defaulted-absence.planted` are found before the tree is read.

The `tri-state-bool` lint rejects `Option<bool>` and the aliases or macro constructors that can hide it.
Three semantic states are a closed enum with three named variants, so every match is exhaustive and no caller has to guess whether `None` means unknown, unrecorded, inherited, or not applicable.

`broad-expectation` additionally refuses crate- or module-wide `expect(dead_code)` and `expect(unsafe_code)`.
The expectation belongs on the exact expression it permits: one existing hit must not license every unsafe or unused item added later.

`unsafe-outside-ffi` refuses `unsafe` — a block, a function, a trait, an implementation, an `unsafe extern` block, an `unsafe(...)` attribute, or the keyword inside a macro — and an `expect`, `allow` or `warn` of `unsafe_code`, in every file but the modules `xtask/src/lints/ffi.rs` names: the engine's `capdir/windows.rs`, `runner/unix.rs`, `runner/windows.rs` and `tempowner/lock.rs` ([ADR 0037](adr/0037-the-report-store-has-one-capability-directory.md) decision 8).
Tests are held to it too, and a path is compared whole, so a `runner/windows.rs` in another crate is not one of them.
The same list is the one `unchecked-cast` reads, so a module that may cross a foreign boundary is exactly a module held to checked conversions, and a new one is named there in the change that argues for it.

`vacuous-cfg` refuses conditions that the syntax proves always true or always false, including `cfg(any())`, `cfg(not(all()))`, `cfg(all())`, and `cfg(not(any()))`.
The rule evaluates nested `all`, `any`, and `not`, descends through `cfg_attr`, repository macro output, and `cfg!`, and leaves real target,
feature, and test predicates alone.
Dead code cannot be hidden from every compiler, and unconditional code cannot wear a conditional-looking attribute as evidence that another configuration checked it.
Qualifying `cfg!` does not hide it, and importing or re-exporting that built-in macro under another name is refused because a source-only walk cannot soundly resolve the macro namespace across files.

The `lints` walk is fail-closed over its declared source universe.
Every Rust source under `compiler-surfaces/`, `crates/`, `xtask/`, and `fuzz/` must be reached, read, and parsed before the gate can pass.
A repository-wide inventory refuses an `.rs` file outside those four roots; `fixtures/` is the one explicit exception because its Rust is external input corpus, not code this workspace ships or runs as a gate.
Root and fuzz Cargo manifests are preflighted before Cargo reads them.
Cargo's complete target inventory and every recursively local normal, build, development, and target dependency must resolve to exact `.rs` members of the same four-root set, never through a `target/` directory.
A literal `include!` may name only a scanned `support/*.rs`; `#[path]` is limited to the exact compiler-surface composition roots.
Computed and macro-generated redirects are refusals.
A qualified `include!` is still a redirect, and importing or re-exporting it under another name is refused at the declaration instead of trusting a file-local spelling to identify compiler input.

Tests are in that set; they do not make an owned `Box<dyn Trait>`, a string error, an aliased escape hatch, or a discarded iterator error harmless.
A borrowed `&dyn Trait` is allowed because it does not erase the owned implementation set.
The other deliberate boundaries are the ones the catalogue names: a glob from a module explicitly named `prelude`;
documentation, SPDX headers, and engine annotations rather than ordinary comments; and tests/testkits spelling perishable handles, terminal bytes, or bounded cleanup calls because their job is to inspect or clean up the exact thing production is forbidden to hand out or implement itself.

Macro definitions and invocations in repository source are inspected recursively as token trees: an owned trait object and an owned pointer receiving a type metavariable are rejected there, and a pointer alias that a repository macro would emit is rejected at its constructor token before a later invocation can use it with `dyn Trait`.
The workspace procedural-macro inventory is closed to `AllVariants`, `integration`, and `unit`.
Its implementation may neither parse or construct opaque tokens, format identifiers, nor compose separately quoted fragments; the one interpolated `quote!` template is the exact closed `AllVariants` implementation.
This is a structural source proof, not a claim that `syn` observes compiler expansion: substituted or external procedural macro output has no source AST for this gate.
The complete locked dependency all-feature graphs of both the root and fuzz workspaces therefore enumerate every procedural-macro package by canonical name, exact version, and Cargo source in `xtask/proc_macro_inventory.txt`; metadata must agree with its corresponding lock file (whose registry entries retain their checksums) and with that exact list.
An arbitrary new external generator is a gate failure, not a silently enlarged trust boundary.
The implementations of the inventoried external macros remain supply-chain inputs rather than source AST this repository claims to inspect.
Known direct generators of owned trait objects (`async-trait`, `async-recursion`, and `typetag`) are additionally denied by canonical Cargo package name, including renamed dependencies.
Renaming or type-aliasing a token primitive, or renaming `format_ident!`, is also refused in the workspace procedural-macro implementation; changing the local name cannot turn opaque identifier synthesis back into inspected Rust.

The workspace also denies Clippy's `unwrap_used`, `expect_used`, `panic`,
`todo`, `unimplemented`, and `unreachable`.
A test or testkit may use `#[expect(clippy::expect_used, reason = "…")]` or the corresponding panic expectation when the panic is the test's failure report or a failed setup precondition.
That is a local, compiler-checked expectation, not a blanket test exemption: a reason is visible at the use site, an unfulfilled expectation fails under denied warnings, and `#[allow]` is one of the catalogue's shapes the repository gate refuses everywhere.

The gates are also tests (`xtask/tests/gates.rs`), so `cargo test` refuses the same things.

`compiler-surfaces` gives `incidental` a compiler-enforced meaning.
It compiles each CLI library again as a private module together with the real binary composition roots.
Workspace `unused = "deny"` then makes a public-looking function with no production caller a type-check error; tests cannot keep it alive in this view.
Public libraries are deliberately not put through that view because callers outside this repository are their production callers.
The `surfaces` gate derives the private-view set from Cargo's actual `compiler-surfaces` binary targets and proves it equals the incidental crates,
so neither adding a crate nor deleting a harness while leaving a ledger entry can silently escape the rule.

`cargo xtask proofaudit <run-directory> [--trace <recording>]` stands apart from `all`, because it is about one completed run rather than about the tree.
It reads that run's `njutest-assurance-report-v1.json` and decides again, with code that never calls the runner's, whether each verdict is the one the recorded evidence supports: whether the columns say what the records they summarise say and add up the way the [assurance contract](assurance-contract.md) states, whether every kill names a target this run itself saw pass on the original tree,
whether the mutations nothing noticed and the `surviving-mutant` findings are the same set, and whether every disposition read back from an earlier run names one a reader could go and read.
Given the run's recording as well, it holds the proof layers to what the run wrote down: no target a proof removed from what could notice a mutation may then be the target that killed it, a route that says no measured target reaches a mutation may not then run one against it, a route the measurement widened has to run something, and a route may not say both that it read an answer back and that it refused one.
An answer a route says was carried from an earlier tree is held to every premise of ADR 0041 again, as `cargo xtask engine-audit` holds the engine's: each configured build keeps `carried-v1.json`, `skeletons-v1.json`, `touched-v1.json` and `catalog-v1.json` beside its engine recording under `builds/<build>/engine`, and the `reuse` layer re-derives P1 to P6 and P8 from them and P7 from that build's control records, derives each record's locus again from the edit the kept catalog holds for its mutant, which must be the edit the report's row says, holds the plan each record was held to to the guards' record at the row's catalog index, and finds a violation in a carried row whose record no build kept.
Given `--root`, the tree the run measured, it reads every body a carried answer rests on again, the locus's own and every one an execution entered, in a file the skeletons' digest of it proves the one measured, whether or not the run mutated anything in it, and holds the digest and start the build kept to those bytes; without one it says, unaudited, that they were not read again.
Its other named layers are `killers`, `acceptances`, `reuse`, `hollow`, `model`, `repair`, and `dimensions`; each name is printed on its remarks and coverage line.
The reach layer is re-derived rather than confirmed, because a route names the targets it removed every execution from: each of those names is held to the targets the run reports, to the targets the same route kept, and to the proofs that route names — and a route that removed every execution while naming nobody is a violation, since nothing reaches a place only if somebody was in a position to notice and did not.
It reads the recording as lines of JSON rather than through the code that wrote them, and a run recorded without `--trace` leaves the layers `unaudited` rather than passed.
A complete report holds its facts per configured build and per catalog part; the audit re-decides the one part of a report that measured one build whole, and refuses a report of several builds with exit code 2 rather than reading one of them as the whole.
A report states no verdict — the verdict is derived from its records — so the verdict is re-decided against the `run-end` the runner recorded, and is `unaudited` where the recording holds none.
Every document is validated against its published schema before any layer reads it.
So is every specimen the audits plant, when it is written rather than when an audit first reads it: `specimens::every_proofaudit_specimen_is_on_the_published_schemas` and `every_engine_audit_specimen_is_on_the_published_schemas` lay each as its audit lays it and hold its report and recordings to the schemas a run's own output is held to.
`njutest::toolchain_sharded_runs` compares the committed sharded recordings and proofaudit specimen with the shapes a real run still writes.
`UPDATE_SHARDED_RUNS=1` records `fixture-assured` in two shards and merges them, sealed and with `--no-seal`; `UPDATE_SPECIMEN_REPORT=1` regenerates the specimen report.
Run the `toolchain_sharded_runs` nextest binary in the `njutest` package with the relevant variable set, then review the recording diff, as with `UPDATE_ENGINE_RUNS=1` for the committed engine runs.
Two real runs of `fixture-durable-calls` with `--crashes` under `standard-v1`, one sealed and one `--no-seal`, are committed under `xtask/tests/testdata/crash-run-*/`, each as its report, the runner's recording and the engine's, and `proofaudit::a_real_crash_run_is_re_decided_clean_sealed_and_native` re-decides both; a change to what a crash run records records them again, with `njutest verify --locked --offline --no-cache --trace --crashes`, and the diff is the review.
Each published schema is compiled once per command, into `schemas::Checkers`, which the command passes to every audit it runs, planted defects included.
A recording is read and held to its schema once, into a `route::Checked` whose type names the producer, and every reader takes that rather than the text, so no reader recompiles a schema, reads a recording again, or can be handed the other producer's lines.

A sharded run is audited the way it was measured: each `verify --shard K/N` run is its own run directory and its own recording, and `cargo xtask proofaudit <shard-run-directory> --trace <its-recording>` re-decides that shard's one part, leaving to the merge what only the whole catalog decides.
`cargo xtask proofaudit <merged-report> --shard <shard> … --traces <directory>` then re-decides each shard against its recording under `<directory>/<its run>` — the layout `.njutest/trace` already has — and holds the merged report to them, each violation named by the `MergeRule` it breaks:
the composition is one division of the catalog, every shard of one count once and in order (`division`); every build holds one part per shard (`parts`); each shard sits where its document says it measured (`placement`); the report is measured under what each shard was (`agreement`) and holds the builds each measured (`builds`); each part is byte for byte the part its shard measured (`bytes`); the merged run is none of its inputs (`identity`); a merge completes no model batch (`models`); every shard, re-decided on its own, holds (`shards`), whose own remarks are carried under its run; and every row a part rests on sealed executions is one its part's own run recorded those executions of, in order (`sealed`), a part whose recording keeps no engine recording leaving its sealed rows `unaudited` rather than affirmed.
Each rule has a defect planted for it that the gate must find by name before any run is read.
A shard the composition names and nobody gave is `unaudited`, a shard given twice or one the report was not merged from is refused, and what only the whole catalog decides is `unaudited` in each shard, since a merged report stores none of it and its reader derives it.
This is [ADR 0004](adr/0004-proof-layers-not-budgets.md) decision 5,
which ships a proof layer only against a re-implementation that is not asked whether it agrees with itself.

The `wire` layer is the same rule for the seams.
It mints the fault catalogue again from the exchanges the recording holds — by the rules and the identity recipe written out in `xtask/src/wire.rs`, which never calls the runner's — and holds it to what the run says became of each question: a question the exchanges license and the recording has nobody putting, a question the run put that no exchange licenses, a question nothing noticed that the report does not name,
and a finding the report carries that no run put.
The identity recipe is pinned as a literal digest in `xtask/tests/wire.rs` and again in `crates/njutest/tests/derive.rs`, so the two implementations agreeing is evidence rather than two copies of one mistake.

The `drift` layer is the same rule for the measurement routing rests on ([ADR 0025](adr/0025-a-reach-that-moves-is-not-a-measurement.md)).
It reads the engine recording under `builds/*/engine/` beside the runner's, and re-derives from its `touch` records alone which targets reached something on an original-code control that they did not reach on their baseline, over the same passing tests.
Each measured target is held to the report's drift record about it (`held`, `moved`, or `not-measured`), a moved one to an `unstable-baseline` finding and every such finding to a moved target, and a target no comparable control recorded to the `drift-not-measured` limitation.
Its planted defect is a control that reached a site its baseline never did, recorded as `held`.

The `knobs` layer is the same rule for what a run varies on purpose ([ADR 0031](adr/0031-a-knob-is-one-control-started-differently.md)).
It reads the engine's `perturbed-control` records, which no other layer reads, and names the knob each control was started under by a table of its own of what each knob sets, so a control started in any other way is a violation.
From the record and the target's baseline `touch` it re-derives what the control established — `stable` or `moved` over the same passing tests, with what moved in each union, `passed` where it was not asked to record, `broke` with the tests that failed, `uncompared` with every reason that holds, or `unsettled` — and holds it to the report's knob record about that target and knob.
A knob the report says was not put is held to there being no control under it, a broken target to an `environment-dependent` finding and a moved one to `environment-dependent-reach`, and every target that compared nothing or was not put to the `knob-not-compared` or `knob-not-put` limitation that names it.
Its planted defect is a control a knob broke, recorded as `stable`.

The `confirmations` layer holds every new `killed`, `waited`, or `unconfirmed` disposition to the control and second run its runner recording carries.
It re-derives whether the original code passed the same target and test, whether the control was asked once and recorded before the confirmation, and whether the second run repeated the expected kill or wait.
A disposition inherited from an interrupted checkpoint is left unaudited because its confirmation belongs to the interrupted run's recording, while one read back from an earlier report is audited there.
A kill sealed executions established owes no native confirmation, since the `evidence` layer holds it to its own executions; a confirmation of one the recording does hold is audited like any other.
Each of the layer's seven named rules has a planted defect the gate must find by that rule's name.

The `executions` layer holds every mutation's reported outcome to the executions of it the recording holds: a `killed` or `unconfirmed` row needs a recorded execution that was killed, a `waited` or step-limited one a recorded execution that ended that way, a `survived` row no recorded execution that did anything but survive, an `unreached` or `compile-rejected` row no execution at all, an `equivalent` one the equivalence layer's `identical` answer, and none of the three that claim the programs agree a killed execution.
A row resting on sealed executions is held to the `sealed-exec` records of the run's engine recordings instead: the executions its evidence names, target, test and ending, must be the ones its engine recorded for it, in order, and where the run kept no engine recording the layer says it could not hold them.
Before it, a report that called its survivor killed, and made its columns, findings, and verdict agree, drew no violation from any layer.
Its planted defects are that kind of lie, told consistently, and a law in `xtask/tests/sentinel.rs` reads every outcome the report schema allows and requires a planted lie for each (`proofaudit::sentinel::lie`) that some layer refuses, so an outcome added to the schema is audited against its executions the day it arrives.
A verdict sealed executions established has no native execution to be held to, so a row that rests on them is held only to the native executions of it the recording does hold.

A layer is handed an execution in one shape only, a native one or a sealed one (`route::Execution`, and `proofaudit`'s `Ran`, which takes the sealed ones from each build's engine recording), so a layer that reads executions places both kinds in a match the compiler holds whole; `route::Routing` hands out no list of either kind alone.
The hollow layer once counted native executions after verdicts had moved to sealed ones, because every layer read the native executions and the sealed records separately and nothing made one place both.
`Layer::reads` says, for every layer, whether it reads no execution, native ones alone (the repair layer, since a disposition run again against a moved target runs with sealing off), or both, and each layer that reads both has a defect planted that only a sealed execution shows (`Layer::sealed_planted`): a sealed detection by a target a proof discharged for `proofs`, a sealed kill read back that nothing ran again for `reuse`, a target whose sealed executions noticed nothing for `hollow`, and sealed executions its engine never recorded for `executions`.
The gate refuses a layer that reads both with nothing so planted, and one that finds nothing where it was planted.
`engine-audit` is held the same way, with the same `route::Reads`: its `trace` layer reads both, and its planted defect is a sealed survivor whose recording says one of its executions detected the mutation; its `proofs` and `work` layers read native executions alone, a discharge being a claim about a native route and the work a count of processes started.
Beside the clean specimen, one whose survivor's route was widened to every target and whose only execution of it is sealed must draw nothing, since a sealed execution is the work a failed premise has to end in.
The `reuse` layer holds a sealed verdict read back to its executions made again on the run's own bench, which is what [ADR 0046](adr/0046-a-verdict-is-what-a-sealed-run-observed.md) decision 7 asks before a kept verdict is believed: the executions the engine recorded of it must be the ones the row rests on, in order.

The `evidence` layer holds every row to what its decision rests on ([ADR 0046](adr/0046-a-verdict-is-what-a-sealed-run-observed.md)), decided again from the evidence the row names.
A mutation the compiler refused names no evidence, and every other row names some.
Sealed executions establish exactly the outcome they stand under: a kill where one detected the mutation, by the target whose execution did first; a survival, or an equivalence, where every one passed; unreached where none ran; and nothing where one came to a doubt and none detected it.
A lead, an outcome only a sealed execution establishes that none did, names every reason a sealed run gives for no verdict, is never accepted, and is counted in `accounting.mutants.observers.unproven`; the `findings` layer owes it an `unproven-mutant` finding, and the `accounting` layer counts it as no answer, so a run holding one assures nothing.
The words for what a sealed execution came to and for why it established nothing are the audit's own, and a law in `xtask/tests/sentinel.rs` holds them to the ones the report schema publishes.

The `soundness` layer re-derives what interpreting the suite came to from the interpreter's recorded run and the output the recording kept of it, and holds the report's `accounting.soundness.executed` and its findings about soundness to that in both directions.
It reads that output as `schema/miri-output.json` publishes it, and the runner reads it the same way: each keeps its own copy of the markers, and a test in each crate holds that copy to the contract, so a marker changed in one reading and not the other fails a gate rather than a run.
A kept output is read only once its size and SHA-256 are the ones its exec record gives, so a copy rewritten after the run is a violation rather than a reading.
It is read only at `output/<sequence number>.txt`, where the runner writes it, through `xtask::confined::read`, which follows no link and reads no more than the mebibyte the runner keeps whole; a copy named anywhere else, cut, missing, or unreadable is unaudited, and the remark says which.
The toolchain's answer to `miri --version` is read the same way, and it says the interpreter is absent only where nothing was launched or it said so, as the runner decides.
Output is read by its structure and never by a phrase anywhere in it: a failing test's captured output says nothing, a diagnostic is the interpreter's own `error: ` line, a result is libtest's exact summary, and a pass needs one for every binary that started; the contract's `cases` are outputs the runner and the audit must each come to the same verdict on.
A report that says the suite was interpreted with no run of the interpreter recorded, or names a failing test under one that ran no test to a result, is a violation; an output that was cut or not kept is unaudited.

`cargo xtask engine-audit <run-directory> [--trace <recording>] [--shard <report>…] [--ledger .rust-mutants.toml]` is the same rule for the engine's own runs.
It reads that run's `run-report-v1.json` and re-decides it in fourteen layers, none of which calls the engine's code; among them:

| Layer | Re-derives |
| --- | --- |
| `identity` | every `id`, minted again from the row's own path, rule, version, byte span, source digest, and edit; the short form as the head of the full one; the indices of the accepted and the refused as one dense catalog |
| `accounting` | every column from the rows, and the equations the columns stand in: the outcomes come to `executed`, `executed + not_run` comes to `cataloged`, and `unreached` is never larger than `not_run` |
| `score` | present exactly when the run decided something, over the columns it is a ratio of |
| `findings` | each kind as a set equality with the rows in both directions, and every finding as one that names a row |
| `expectations` | `met`, `stale`, and `unmatched` against the rows they name, and each accepted row against the one claim that accounted for it |
| `exit` | the code the run returned, from what it found |
| `merge` | the parts of one catalog: every `K/N` exactly once, same digests/scope/tool versions, disjoint indices, and the whole they come to |
| `proofs` | every discharge against the measurement and the catalog the run kept: a target that covered the body it was discharged from, a discharge whose premises are missing, a guard record that keeps no `bodies` or `infected` for the target read as one that says nothing rather than one that saw nothing, a discharged pair that then ran, the `discharged` column, and a mutant that never ran and whose reason the recording does not give |
| `trace` | every row against the recording of what actually ran: the target it names ran, its outcome is that execution's, a believed timeout repeated and a step-limit stop carried the notice that established it, instrumenting moved no line, every refusal was condemned by a round, a discharged target did not then run, an unreached route ran nothing, and every target the build produced was verified; a recording with no build record, and a record whose list or index this audit cannot read, leave what it would have held unaudited rather than read as nothing |
| `ledger` | every survivor as one the ledger accepts with a reason, and every acceptance, by identity or by locator with or without its line and count, as one the run still holds in the form it was written in; an entry in a form the engine does not read refuses the ledger |
| `entry` | every site a test reached and every mutation a test noticed as lying in an item that test entered, by the item catalog and `entered` of `touched-v1.json`; every mutation as sitting in a measurable item whose name is the row's `item`; a record that keeps no catalog, or a target whose record keeps no `reached`, or reached something and keeps no `entered`, is unaudited rather than read as one whose tests entered nothing |

Its output and exit codes are `proofaudit`'s: one line per remark, one `layer:` line per layer, a summary line, and 0, 1, or 2.
Before it reads the run, it re-decides a clean synthetic run (`xtask::engineaudit::sentinel::clean`), in which no layer may find anything, and every defect `Layer::planted` holds for each layer, each of which that layer must report; a layer that fires on the clean run or misses a defect planted for it stops the gate with exit code 2 and `the <layer> layer is blind`, before the run is read.
Three runs of the fixtures are committed under `xtask/tests/testdata/engine-run-*/` and a test re-decides all three, so a change that makes the engine disagree with itself fails in the ordinary suite.
They are recorded, not written: `crates/rust-mutants-cli/tests/toolchain_engine_runs.rs` runs each fixture again as they were recorded — every tier, offline, locked, with its recording, under an empty cache and the least environment a nested run needs — and refuses a committed run whose documents or events have a shape today's engine no longer records; `UPDATE_ENGINE_RUNS=1` records them again, and the diff is the review.

`mise run dogfood:audit` and `mise run dogfood:engine:audit` are those rules as one command each: they run this workspace through the release build, keep the recording, and re-decide it.

```console
$ mise run dogfood:audit
proofaudit: 11 planted defects found first, each by the layer it was planted for, and the clean specimen drew none
proofaudit: 20260906T052111Z-047fc6: 39 mutants and 16 targets re-decided; 0 violations, 1 unaudited
```

Where the recording does not carry enough to decide something again — which survivors a reviewer accepted, whether the targets a reused disposition rests on keep the behaviour keys they had, which regions a route was decided from — the gate says `unaudited` and counts it apart from the violations, because fail-closed is never turning "I cannot check this" into "this is fine", and equally never into "this is broken".
A run that kept no recording has not said it ran nothing again, so the repair layer is `unaudited` where the report records a moved target; a limitation that names targets names them in its detail's closing list, and one whose detail closes on no list is refused as not the shape a run writes rather than read as naming none; and a report's model completion is held to its contract, so a verified-v1 run that says no model was required, or another contract that completes a batch, is refused.
What a reused disposition was routed under is re-decided: its route names the run the report says it was read back from, nothing of it ran, and a kill's target is one the route still reaches (`not-routed`, or `filter-differs` for an answer carried across an edit).
One line per remark names its layer and its subject.
Then every layer says how far it got in one `layer:` line: `re-decided`, `partly re-decided` where an `unaudited` line says what was not, or `nothing to re-decide` and why, so a layer that had nothing to look at is never read as one that looked and agreed.
A layer returns a `Decided` that only those three outcomes make, and the audit calls every layer through an exhaustive match over `Layer`, so a layer cannot end without saying which.
A merge's layers are re-decided only where every shard was given and none fell short.
A summary line closes the report, and the exit code is 1 with violations, 3 with none and something left `unaudited`, 0 only when every layer was decided, and 2 when the run directory could not be read at all, so a step that reads only the code cannot take an audit that looked at part of a run for one that looked at all of it.
Before it reads the run, `proofaudit` re-decides a clean synthetic run (`xtask::proofaudit::sentinel::clean`), in which no layer may find anything, and every defect `Layer::planted` holds for each of its twenty-one layers, each of which that layer must report; a layer that fires on the clean run or misses a defect planted for it stops the gate with exit code 2 and `the <layer> layer is blind`, before the run is read.

### Security before a push

`mise run security:local`, also called by `mise run check`, runs the workspace's syntax gates before any push.
`raw-buffer-pointer` refuses raw record reads, writes, pointer arithmetic and dereferences in unsafe scopes, renamed raw readers, macro-token forms, wrapping pointer arithmetic and explicit or inferred casts of buffer pointers to record types outside `capdir::records`.
Pointer conversion to the foreign call's opaque argument type remains an FFI boundary, not a record reader.
`capdir::records::Buffer` owns initialized, aligned storage, and its borrowed `Record` bounds every field and child record before it can be read.
The Windows capability directory uses it for self-relative security descriptors, ACLs, SIDs, process-token information, directory batches and rename payloads.
`sensitive-name` refuses unprotected credential-shaped bindings, constants, statics, enum constructors, fields, parameters and value-returning functions, including `account` and `accounts`, whose meaning CodeQL reads as account information.
Tests of counts and harness reports use those domain names; actual credentials use `rust_mutants::sensitive::Sensitive<T>`, whose `Debug` and `Display` always redact.
Unit-returning test names describe behavior and introduce no credential value.
Both rules find their planted shapes before reading the workspace, including source behind another platform's `cfg`.
See [ADR 0049](adr/0049-os-records-and-sensitive-values-carry-their-boundaries.md) for the causes, representations and sweep.

`mise run security:codeql`, also required by `mise run check`, runs the unfiltered Rust `security-extended` query suite with the pinned official CodeQL 2.27.1 bundle.
The typed xtask creates a fresh exclusive generation under `target/codeql` and writes its own `results.sarif`, retaining every successful or failed database.
Each generation records its actual owner, executable version, source, complete bundle, query and user-configuration identities before and after execution.
An invocation failure, changed input, incomplete result or any security finding fails the gate; the check downloads nothing.
A later successful generation does not explain a previous checksum or import failure, whose original database and logs remain evidence.
Failed-analysis diagnostic exports are diagnostics, not completed security-query results.
`mise run setup:codeql` downloads and verifies the [official complete bundle](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/set-up-codeql-cli) once into the user's cache, before going offline.
The versioned cache contains the CLI, Rust extractor and query packs; the check refuses a missing bundle or a different version and never installs or downloads a query.
macOS ARM64 runs the official macOS x86-64 bundle through an already available Rosetta installation, as this campaign's Mac does; setup and execution fail explicitly where that interpreter is unavailable.
Linux and Windows use their platform's bundle, and `NJUTEST_CODEQL_CACHE` can name the cache's root.
The structural gate also runs independently of the CLI and reads source behind every platform's `cfg`.
It does not claim to reproduce CodeQL's general interprocedural taint analysis.
CI requires the `CodeQL required` job: Rust and Actions extraction and analysis must both finish successfully using the same pinned CLI bundle, with `security-events: write` to upload their results.
Both matrix entries then require a SARIF report and fail on any finding, just as the local Rust task does.
The query configuration excludes no source paths and suppresses no query or alert.

`rust-toolchain.toml` is the single source for the stable compiler and the dated `[njutest].nightly` used by Miri and fuzzing.
The setup action reads the nightly with `scripts/toolchain.py`; mise reads both pins directly and exports `NJUTEST_NIGHTLY`.
Workflow tests refuse floating selectors and independently pinned installations.
The `soundness` CI job installs that nightly with Miri and rust-src, then interprets `cargo +"$NJUTEST_NIGHTLY" miri test --locked -p rust-mutants --lib capdir::records::tests::` before its deep-contract fixture.
The same command is available locally as `mise run security:miri`.
The same seven synthetic-buffer tests run natively on every host, and the Windows capability-directory suite exercises the FFI with real ACLs, process SIDs, multiple directory batches and long UTF-16 renames.
From this checkout, `domyjob run win --env CARGO_BUILD_JOBS=6 -- mise x -- cargo nextest run --locked --all-features -p rust-mutants --lib --test suite -E 'test(capdir::) | test(libtest::) | test(sensitive::)'` sends uncommitted source for that check.
`mise run lint:windows` checks the Windows source through Clippy with warnings denied.

### A gate finds what was planted for it before it is believed

A gate that cannot see a shape reports that the shape is absent, and that report is green.
`wildcard-over-our-own` passed for as long as syn 3 put a match arm's guard inside its pattern, because the reader returned nothing for a guarded arm and a gate that finds nothing passes; the pre-push gate refused every push while its own eight tests, each feeding a newline-terminated input, stayed green.
Neither was a missing gate.
Each was a gate that was evidence only about what it could see.

So `lints`, `devgates`, `engine-audit` and `proofaudit` each start with a positive control.
Every kind a gate says it detects has a planted example, reached through a total match over the kind (`Kind::planted`, `SeamKind::planted`, and each audit's `Layer::planted`), so a kind added without one does not compile.
For the two scans the examples are files under `xtask/sentinels/`; for the two audits each is a defect laid over a clean synthetic run, which no layer may find anything in.
The gate reads each planted example with the code that reads the real tree or the real run, and a kind not found in one of its examples stops the gate with `the <kind> check is blind`, or `the <layer> layer is blind` and exit code 2 for an audit: nothing it would have said is believed until the example is found again.
The planted files are text, not `.rs`, so they are never a file of this tree, a finding of it, or a region of its coverage.

A planted file holds one or more shapes, each one form of the kind:

```text
=== guarded-arm tree
--- crates/app/src/lib.rs
<the file>
=== by-full-path source crates/app/src/lib.rs
<the file>
```

A `source` shape is one file read by the per-file scan under the path it names, because some rules switch on the path.
A `tree` shape is laid over the smallest repository the gates accept (`xtask::sentinel::lay`) and read by the whole gate, which is how the rules that look across files see it.
Each shape is read on its own, so one cannot make another's finding appear.

The whole gate decides from a `Tree` (`xtask::gates::tree`): the repository's facts, read once and handed to every check that decides from them.
Reading one is one listing by git and one question to cargo for each graph, the root and the fuzz workspace, and one more for a graph that only a path dependency reaches.
The questions go through an `Ask` the reading is handed, which is how a test counts them.
Each check used to ask for itself, so one scan listed the tree four times and asked cargo about each graph twice, and the lint sentinel, which scans every `tree` shape, started 182 processes and ran past its minute on a loaded machine.
A planted tree is the files it plants, so git is asked nothing about it.
Cargo's reading of the skeleton is taken once and stands for every shape whose files leave what cargo reads as it was: a file cargo already reads as a target's source, or a Rust module below a `src` directory that is no target's root.
A shape that plants anything else, such as a test target, is read by cargo again.
`xtask/tests/sentinel.rs` pins the count: the lint sentinel asks git nothing and cargo four times, and a shape that makes it ask more changes that test.
It also holds every planted tree's reading to the one cargo gives when asked afresh, since a reused reading that dropped a target would leave every finding standing and still be a tree no repository has.
When a rule learns a new form, the form gets a shape of its own beside the test that taught it.
A shape proves that its form is found, not which reader found it.
With the guard reader removed, a guarded arm over a typed parameter was still found, because the parameter's type named the set; only a scrutinee with no typed binding leaves the guarded arm as the one thing naming the set, and that is the shape that went red.
So a shape is written against the reader it exists for, and checked by removing that reader and watching the gate refuse.

## One machine, several sessions

Several sessions develop this repository on one machine at once, each in a worktree of its own, and a run that compiles or tests the whole workspace uses all of the machine.
Two of them together do not finish sooner than one after the other: each takes about twice as long, and a test with a bound starts failing for a reason that is about the machine and not the code.
[ADR 0030](adr/0030-one-machine-several-sessions.md) records the decision; what it means in practice is below.

**One gate tree per repository.** `cargo xtask pre-push` keys its tree by the repository's common Git directory, not by the worktree, and keeps it under the user's cache directory (`~/Library/Caches/njutest/pre-push` on macOS, `$XDG_CACHE_HOME/njutest/pre-push` elsewhere, or `NJUTEST_PRE_PUSH_CACHE`).
Cargo writes each package's absolute path into its fingerprints, so a tree per worktree made every push from a fresh worktree — which is every push the merge queue makes — a build from nothing.
The tree is checked out in place, so only the files that differ from the last push get a new modification time and only what they feed is compiled again.
The gate owns that directory the way [ADR 0006](adr/0006-every-temporary-directory-has-an-owner.md) says every temporary directory is owned: it holds `owner.lock` for as long as it runs, and `owner.json` marks the directory a cache keyed to the repository's common Git directory.
A collector reading the pair leaves the directory alone while the lock is held and keeps it for as long as the repository exists, which is what a directory the next push wants warm needs.

**One whole-workspace run at a time.** `cargo xtask slot heavy -- <command>` runs a command once this machine's `heavy` lane is free and holds the lane until the command ends; the pre-push gate takes the same lane before it touches its tree.
A run that has to wait says whom it is waiting for — pid, worktree, revision, command, and the load when that run started — and repeats it every thirty seconds.
It waits for as long as the holder's work shows something new, as [ADR 0026](adr/0026-a-bound-measures-quiet-not-duration.md) bounds an execution: the holder's record, and every process of the groups the record names with the processor time each has used, as `ps` lists them.
A holder whose work shows nothing new for `NJUTEST_SLOT_QUIET_SECONDS` (600 by default) is stalled, and the run behind it stops with `XT0203` naming it rather than wait for it forever; a holder that is merely slow keeps changing what it shows, and is waited for however long it takes, and a look that fails shows nothing new.
Only a machine that can list a group's processes can tell the two apart, so on Windows the lock alone decides, as it does for the order of the line.
Runs that wait go in in the order they began to wait: each takes a ticket, and a run that died while it waited gives its place up (on Windows the lock alone decides).
The lane is an operating-system lock held by the xtask process and closed on exec, so a daemon started along the way (the compilation cache's server, Git's file monitor) cannot carry it off, and a holder that dies, however it dies, lets the next run in.
The work a dead holder started answers to nobody, so the next holder asks its group to stop, kills it after ten seconds, and goes in only once it has ended, saying each step; a loop left running by a test killed midway once held the lane for every session on the machine while runs waited for it to end on its own.
Inside a held lane `NJUTEST_SLOT_HELD` names it, and asking for it again passes straight through: the gate hands it to its check, so a `cargo xtask slot heavy` somewhere inside the check does not wait for the gate.
The gate's tree has a lane of its own, taken whatever `NJUTEST_SLOT_HELD` says, so two gates never write one tree at once.
The work a lane admits runs in a process group of its own; `SIGINT`, `SIGTERM` and `SIGHUP` stop that whole group before the holder ends, and a bound stops it with `SIGTERM`, then `SIGKILL` after five seconds.

Native filesystem subscriptions are retained before the first lane observation.
On macOS they use the FSEvents backend of the pinned `notify`, which needs no file descriptor for each observed file.
Other platforms retain their native recommended backend.
Resource changes coalesce into a retained wake, while observation failures and counted-event overflow remain sticky refusals.
Waiting uses the original semantic deadline and never a polling interval.

**One pass, bounded by quiet.** The gate runs `mise run check` once, with its output passed on as it arrives.
Following [ADR 0026](adr/0026-a-bound-measures-quiet-not-duration.md), what stops it is quiet rather than duration: a check that says nothing for `NJUTEST_PUSH_QUIET_SECONDS` (600 by default) is stopped, and `NJUTEST_PUSH_BUDGET_SECONDS` (3600) is only the ceiling behind it.
A check that is slow because the machine is loaded keeps talking, so it is not stopped for how long it took.
The lane's record names every group its work ran in, the holder's and each nested run's, with when each leader started; a holder that lets the lane go itself writes `released`, and the next run leaves what that work left behind, while a holder killed outright leaves groups the next run asks to stop, then kills, going in only once none of them holds a process that has not ended; a process that started a session of its own is outside every group the record names, and is left running.
A line goes into the record whole, in one write under the record's lock; a writer killed in the middle of one leaves a piece with no newline, and the next writer ends that piece with a NUL and a newline before writing its own, so the two are never read as one line.
A reader takes only a line that ends in a newline, holds no NUL and is text, names every other piece it finds, and refuses a record it cannot read rather than taking it for none.
A narrowed run — one crate, one test binary, one filter — does not take the lane: it is the inner loop, and queueing it behind a push would cost more than it saves.
Run a whole-workspace command by hand as `cargo xtask slot heavy -- cargo nextest run --workspace --all-targets --all-features`.

**A complete proof is remembered under its actual inputs.** The first gate must pass both its unchanged warm check and the complete cold Cargo check before publishing a reusable receipt.
The receipt binds the commit and base, the actual gate and selected tool bytes, both Rust toolchains and components, resolved external dependency sources, effective environment, security databases and query bundles.
Changed or missing inputs require both checks again; elapsed time alone never makes a proof valid.
Publication occurs only if those inputs and the exact checked tree still match after both stages succeed.

**The tools the gates run are the ones mise pins.** `cargo xtask tools` establishes it rather than assuming it: for every `cargo:` pin in mise.toml it resolves the executable through `mise which`, selects that executable ahead of any earlier PATH or Cargo-home shadow, and asks `cargo <subcommand> --version` — through Cargo's external-subcommand protocol, never the plugin directly — requiring the pinned version to be what answers.
The pins in mise.toml are metadata until something does this: a Homebrew `cargo-nextest` 0.9.146 sat earlier on the path than mise's 0.9.140 and every `cargo nextest` the tasks dispatched answered with it, and `mise which cargo-nextest` from a directory outside the project answers nothing because the pin is not active there, which is the single-resolver rule the campaign's pinned-cargo helper encodes and this gate now states in the repository.
`mise run doctor` reports the same selection, naming the pinned executable and the shadow where one stands in front of it.

**Every temporary directory has an owner.** `mise run test:fast` and CI's fast suite run under `cargo xtask tidy`, which hands the suite an empty temporary directory and fails naming whatever it finds there afterwards ([ADR 0006](adr/0006-every-temporary-directory-has-an-owner.md)).
The refusal names the owner a leftover's `owner.json` records, where it records one, so it answers who made the directory rather than only where it sits.
Synchronous test scratch takes `njutest_devkit::temporary::Temporary`, which names its owner and closes once after its users end.
A compilation cache takes `CacheDirectory`, whose cleanup belongs to the suite parent until the actual producer process ends.
Wasmtime starts a detached cache writer that can outlive a runner value.
A successful removal or an engine drop does not prove that writer ended.
The typed `CompilationCache` consumer and the planted `unowned-cache-directory` gate refuse publication through raw temporary cleanup.
A failed synchronous removal is reported, and tidy still refuses the leftover.
Before the rule, one day's runs left 1,545 directories in the machine's shared one.
A test that needs a project tree takes `njutest_devkit::paths::Project`, whose root sits inside a directory of its own, and `temp_beside` refuses a root that sits directly in the shared temporary directory.

**The machine has to let a new executable run.** macOS evaluates every newly written executable before its first run, and under the load several sessions make that cost seconds per file — see [the limitation](limitations.md#on-macos-measure-what-an-execution-costs-before-measuring-anything-else).
Every relinked test binary, fixture build, and mutant pays it.
A test that needs a program at another path starts a copy of it, never a hard link to a program that other tests run.
On December 26, 2026, one such link made each program start on this Mac wait up to 41 seconds, and 14 tests of the same suite ran past their minute.
Switch the applications that start the sessions on under System Settings → Privacy & Security → Developer Tools; on the development machine that is the terminal and the multiplexer running in it.

## Test harness

`crates/njutest-devkit` is test-only support shared by every crate: the golden-file comparison, the workspace and fixture paths, the `cargo` that built the test binary, a throwaway copy of a fixture project, and the scripted toolchain.
Each crate's `testkit` module (behind `cfg(test)` or the `testkit` feature) holds its own fakes; production code may import neither, and `devgates` checks.

### Two halves of the suite

A suite that starts a real `cargo` is named `toolchain_*.rs`, and every other one is not.
`mise run test:fast` is the inner loop and runs the second half in seconds; `mise run test:slow` runs the first; `mise run test` runs both and the doctests, which is what the pipeline runs.
`cargo xtask test`'s own suite (`xtask/tests/tasks.rs`) holds the naming to the rule, so a test that quietly starts a toolchain cannot land in the inner loop.

### One binary per crate

Every file under a crate's `tests/` that needs no toolchain is a module of one binary, `tests/suite.rs`, rather than a binary of its own; each `toolchain_*.rs` stays a `[[test]]` with its own name, so the two halves are still told apart by binary.
About two hundred and seventy test executables were each linked against the whole dependency graph after every change to a library, which was nine tenths of the CPU an incremental `cargo test` spent; a crate now links one for the fast half.
With `autotests = false` a file nothing names is never compiled and never fails, so `xtask/tests/suites.rs` requires every top-level test file to be named exactly once — a module of the suite, or a toolchain `[[test]]` — and every name to be a file.
A test is run by its path within the suite, `cargo test -p xtask --test suite docs::`, and a test that runs its own binary again names itself through `njutest_devkit::process::test_name(module_path!(), …)`, which is right in either shape.

### The platform this machine is not

The pipeline runs the suite on Linux, macOS, and Windows, and most of what the other two answer differently needs their machine to find out.
The complete test and coverage steps use three nextest threads and report every passed test with its duration.
Their step deadlines leave time before the existing job deadlines to upload JUnit and engine cost records with `if: always()`.
`mise run test:cost` uses the same three-thread, three-build-job shape and records machine load and observed toolchain concurrency beside the suite measurements.
Code behind `#[cfg(windows)]` does not: this machine's compiler never reads it, so a workspace that builds here can fail to build there on a lint nobody could have seen.
`mise run lint:windows` asks for the reading without the machine: it is clippy for the Windows target with every warning an error, since a type check passes a lint that CI's Windows job fails on.
Where the machine has no MSVC C headers — a Mac with the stock clang does not — the cross clippy stops in a C dependency's `#include` before Rust reads one cfg, and the task says so and refuses rather than presenting that as a reading; the supported native route is `cargo xtask remote-check --machines <file>`, which preserves the configured checks on a real Windows machine.
It needs the target's standard library once:

```console
$ rustup target add x86_64-pc-windows-msvc
$ mise run lint:windows
```

It is not part of `mise run check`, because a machine without that target installed would fail a gate for the want of a download rather than for anything about the change.

Where the other machines are at hand, `cargo xtask remote-check --machines <file>` asks them rather than the pipeline.
It puts the configured checks to every machine the file names, all at once:
each machine is asked which commits its clone already has, sent a bundle of only the rest, and runs the file's command in a worktree kept warm between runs.
An immutable domyjob input snapshot carries the exact bundle and complete shell script.
The finite Bash or PowerShell argument vector names that script file, preserving its bytes independently of the transport's per-argument bound.
What failed comes back as the failing lines; each machine's whole output stays in `target/remote-check/<commit>/`.

```toml
command = "cargo nextest run --locked --workspace --all-targets --all-features --no-fail-fast --retries 1"

[[machine]]
name = "linux"
host = "linux"
shell = "posix"
repository = "~/projects/njutest"
worktree = "~/projects/njutest-gate"

[[machine]]
name = "windows"
host = "win"
shell = "powershell"
repository = 'C:\Users\someone\projects\njutest'
worktree = 'C:\Users\someone\projects\njutest-gate'
prelude = "$env:PATH = 'C:\\Program Files\\Git\\bin;' + $env:PATH"
```

`prelude` is what makes a machine's session look like the pipeline's: the pipeline's Windows runner has Git's `sh` on its path, and an `ssh` session does not.
A test that writes its child as a shell script takes its shell from `njutest_devkit::paths::posix_sh`, which also looks beside the `git` on the path, so a machine with Git for Windows needs no prelude for that; one without either stops with what to install, not with a test reading an empty output.
A machine's session also compiles through the cache `mise.toml` names as `RUSTC_WRAPPER`, which the pipeline clears.
So a test that gives the run it drives a home of its own takes it from `njutest_devkit::paths::given_home`, which leaves that cache out: sccache reads its configuration from the home, and on Windows it panics under one it was not configured in.
A machine's `target_dir` is for a disk that cannot hold another build; leaving it unset keeps every test's own builds in the worktree, which is where the pipeline has them.
The file names machines and paths that are nobody else's, so it lives outside the repository, and the command is not part of any gate.

### Which half a rule goes in

The split is about speed, and it decides something else as well: **whether a mutation run can see that a rule is held.** The guards record which test reached which mutation in the process they run in, and a test that starts the binary in another process leaves no record there.
So a mutation of the runner's own code is never routed to a `toolchain_*` target, and an assertion that lives only there is one the measurement cannot attribute to anything.
The rule is held; the run reports a survivor.

That happened here on 2026-09-09 to `assure/run.rs`'s first stage.
A test in `toolchain_verify.rs` asserted that a verification names each stage as it starts, breaking the rule failed that test, and the mutation survived the run anyway, because the route named `toolchain_watch` — the one test that drives the runner in this process.
Moving the assertion there, unchanged, killed it.

So: **a rule about what this code does goes in an in-process test**, and a rule about what a person typing a command gets — the exit code, which stream a line went to, the files left behind — goes in a `toolchain_*` one, where it cannot be observed any other way.
When a survivor's route names only `toolchain_*` targets, the question to ask first is not "what test is missing" but "is the test somewhere the measurement can see".

A whole run in this process is `njutest::run_from` with an `Environment` the test builds, and it reaches every phase the configuration turns on.
That is what `toolchain_watch.rs` does, and it is why a `.njutest.toml` written into a copied fixture is the lever for a whole cluster of survivors rather than one:
`[execution] timeout` with a fixture that is slow once reaches the bound that expires and the quiet measurement after it, `[mutation] equivalence` reaches the layer that removes findings, `[resources]` and `[generation]` reach the providers, and a `fuzz/fuzz_targets` directory reaches the gap a run states about targets nobody asked it to drive.
Each of those was measured as unreached until a run in this process was configured into it.

A suite already written against a spawned process does not have to be rewritten to move here.
`njutest_devkit::process::answered(code, out, err)` hands back a `std::process::Output` for a command driven through the entry point, so a file changes in one function and every assertion in it stays as it was.
Both products' command suites were moved that way on 2026-09-11; what still starts a process is what is about one — an interrupt, a hang, a panic, a stream read while it is being written, the language server's stdio, and the three suites whose subject is a variable a process inherits.
That last kind must stay.
An instrumented child keeps a valid outer identity; a refusal test removes its activation and catalog and adds an incomplete touch mode so the composition root, rather than a stale generated runtime, answers the question.

### The scripted toolchain

`njutest_devkit::fake_cargo` writes a script of invocations —
program, argument prefix, environment, and what to print, write, wait, and exit with — and `crates/rust-mutants/examples/fake_cargo.rs` is the program that answers it as `cargo`, as `rustc`, as a coverage tool, or as a test binary.
It is an example rather than a binary of the devkit because `--all-targets`, `cargo nextest`, and `cargo llvm-cov` build the examples of a crate under test on every platform and build no binary of a dev-dependency on any of them.
A command no entry matches exits 99 with its own command line on stderr: a suite that forgot to script something says what it forgot.

That is what lets `crates/rust-mutants/tests/workspace.rs` hold the engine to every refusal it can report about a toolchain — a cargo that is not a file, a banner with no release line, metadata that is not metadata, a stream whose second line is not a message, a build that outruns its timeout — in a fifth of a second and with no toolchain at all.

### A copy of a fixture

`njutest_devkit::fixture::Fixture::copy` is the tree a suite hands to the thing it is testing.
The copy is canonical, because a path a run reports has to compare equal to the one the test holds; its temporary and cache directories sit beside the tree, because a cache under the root would change the tree's own digest every time a run wrote to it; and `copy_with_siblings` puts a second fixture next to the first, which is what a path dependency that climbs out of the tree needs.

### Line endings

`.gitattributes` says `* -text`, so a checkout is byte-exact everywhere: an identity hashes the exact bytes of the file it was cut from, and a CRLF checkout would change every source digest and therefore every mutant ID.
The CRLF variants the tests use are **derived** from the LF inputs by `rust_mutants::testkit::source::crlf` rather than committed.
A committed copy is a second spelling of the same program that a checkout, an editor, or a careless rewrite can quietly change, and then the test proves the two copies agree rather than that the engine handles both endings.
What the tests hold the engine to: the same candidates at the same lines and columns, the same line count after instrumenting, the same rewrite, the same fates, and identities of its own.

### Golden files

`golden(path, got)` compares recorded bytes against a file, byte for byte,
and reports one failure that names the file and shows a unified diff.
Without `UPDATE_GOLDEN=1` the comparison is read-only, and a missing file is a failure rather than a silent first recording.
`TRYBUILD=overwrite` is the same switch for the compile-error goldens of the attribute macros.
The fuzz seeds that copy something of this repository are goldens too, recorded by the same switch from what they copy, as [the fuzz README](../fuzz/README.md#seeds) says.

### The WASI conformance suite

`cargo xtask wasi-testsuite [--cache <dir>]` holds the sealed host to WebAssembly/wasi-testsuite's preview1 tests, as [the sealed host](engine/sealed-host.md#the-official-conformance-suite) says; `mise run wasi-testsuite` runs it with its cache in the user's cache directory, `mise run check:full` runs that, and so does the CI job `wasi-testsuite`.
The suite is not in this repository, since its prebuilt Rust tests carry their debug information and the whole is 97 MB.
The command fetches the commit `crates/rust-mutants/tests/wasi-testsuite.toml` pins into the cache once, with git, and verifies it by its id on every run; a checkout that differs from its commit is refused (`XT8003`), and removing it has the next run fetch it afresh.
The harness is `rust-mutants`' ignored test `wasi_testsuite::every_preview1_test_ends_as_the_expectations_say`, which the command runs with the checkout named in `NJUTEST_WASI_TESTSUITE`, and which fails naming every departure (`XT8005`).
The rest of `crates/rust-mutants/tests/wasi_testsuite.rs` runs in the inner loop and holds the expectations without the suite: every test named once, every refusal a function and a reason of the host, and every refused test tied to the row of the import table that documents it.
To move the pin, change `commit`, run the command, and write what the host gives for each test it names: a test added upstream is one the file does not name, and one removed is a name the suite does not hold.
A result that is neither a pass nor a refusal the import table documents is a defect of the host, closed there with a test of its own in `crates/rust-mutants-sealed/tests/`.

### Fixture projects

`fixtures/` holds independent cargo projects the suites drive with a real `cargo`, offline.
Each states its purpose in a `README.md` and, where it exists to have a known fate under mutation, a table of every mutant and its expected outcome.
See [fixtures/README.md](../fixtures/README.md).

### Fuzz targets

`fuzz/` is a standalone cargo-fuzz crate (nightly, sanitizer) with one target per fail-closed parser or byte transformation of the engine; each target states one property in its doc comment and `fuzz/README.md` lists them.
`mise run fuzz:smoke` runs each target for 2000 executions with seed 1.
The `fuzz` workflow runs each target for 5,000 executions with seed 1 during release verification or on request.
Its bounds establish finite exploration, and a timeout supplies no passing release evidence.
A crash reproducer worth keeping goes under `fuzz/regressions/<target>/`, where every later run replays it before exploring, and becomes a regular test that reads it; `xtask/tests/fuzz_ledger.rs` refuses a kept crash no test reads.
`xtask/tests/fuzz_ledger.rs` keeps the four places that name the targets in step: the source files, the manifest stanzas (each with `bench = false`, so `cargo bench` never builds a sanitizer target), the README rows, and the release workflow's matrix.

The standalone targets need a separate compile check because `cargo test --workspace` does not build them.
`mise run fuzz:clippy` — part of `mise run lint`, and a step of the CI lint job — puts the crate through the root Clippy policy on the toolchain the workspace uses, which compiles it and is the cheapest thing that would have noticed.

### The documentation

`docs/` is an mdbook: `mise run book` builds it into `target/book`, and `mise run book:serve` reloads it as the pages change.
Nothing is written for the book — the pages are the ones this repository already keeps, and `docs/SUMMARY.md` is the order to read them in.

Two gates hold the summary and the pages to each other, one in each direction.
mdbook is configured with `create-missing = false`, so a summary that names a page nobody holds fails the build; `xtask/tests/docs.rs` refuses a page the summary does not name.
Without the second one a new page is simply absent from the book, which nobody notices, because a book that is missing a chapter looks exactly like a book that never had it.

### Coverage

The release-only `coverage` job in `ci.yml` runs the suite once under `cargo llvm-cov` and then ratchets four numbers: the workspace at 80% of regions, `rust-mutants` at 87%, `rust-mutants-cli` at 85%, and `xtask` at 80%.
Each floor is a little under what the suite reaches, so an ordinary change has room and a change that drops a whole area does not.
**A floor is raised when a suite earns it and never lowered**; lowering one is a decision to argue for in the pull request that does it.

The job builds the examples inside the coverage environment before running the suite.
`nextest` builds the test targets and nothing else, and part of this suite drives a scripted `cargo` that lives in an example, so without that step every suite that uses it fails for want of a binary rather than for a reason.
The same is true locally: `cargo llvm-cov nextest` needs `cargo llvm-cov show-env` and a `cargo build --examples -p rust-mutants` in between.

### Ledgers the documentation keeps

A page that names a set the code also names goes stale silently, so each such pair is a test: `crates/rust-mutants/tests/docs_ledger.rs` holds the trace page to `trace::EVERY_TYPE`, the architecture page's skips to `SkipReason::ALL`, the operators page to `CANONICAL_TABLE` and its two counts,
and the limitations page to `rust_mutants::limitation::ALL`, and refuses a page under `docs/` that does not say whether what it describes is implemented.
`crates/rust-mutants-cli/tests/docs_ledger.rs` holds the configuration page to the keys the reader accepts in both directions, and the JSON page to `FindingKind::ALL` and the exit codes.
`xtask/tests/docs.rs` holds `docs/ci.md` to the workflows and the jobs they hold.

### Error codes

Every error variant carries a code; `docs/errors.md` is the ledger, and a test in each crate keeps the two equal in both directions.

## Diagnostics

Everything a run does is recordable: the runner's current [trace v1](trace-v1.md) (with [trace v1](trace-v1.md) retained as a historical contract), the engine's current [trace v1](engine/trace.md), `--keep-temp`, the diagnostics bundle of a failed run, and the `explain` family of commands.
The rule for all of it is [ADR 0002](adr/0002-trace-is-not-evidence.md): never a claim, never a failure, always honest about what was dropped.

Both products bundle a run the same way.
`rust-mutants doctor` says what the engine would find in this environment, and `rust-mutants diagnostics` gathers one run — report, catalog, measurement, probe logs, recording, configuration,
doctor document, toolchain — into one directory to attach to an issue, with the names of the variables that were set and none of their values.
What to reach for when something is wrong is [engine troubleshooting](engine/troubleshooting.md).

`njutest trace summary` is where a person asks where a run went.
It counts the events by type, times every stage the run said it had reached, counts the commands by program, says how many executions each proof removed, and names the slowest commands.
A run records the engine's own trace in a directory beside its own, and the summary reads that too: the engine does most of a run — the snapshot, the instrumentation, the validation rounds, the builds — so a summary that read only the runner's would leave the larger part of every run unaccounted for.
Both are read with one command:

```console
njutest verify --trace
njutest trace summary
```

The numbers are the ones to optimise against, and the rule for acting on them is [ADR 0004](adr/0004-proof-layers-not-budgets.md): a run that is too slow is a run missing a proof, or doing work nothing reads — never a run that should measure less.

## The catalog

The developer-facing infrastructure, and the milestone it arrives in:

| Means | For | Arrives |
| --- | --- | --- |
| devkit (golden, paths), error-code ledger, `cargo xtask` gates, `bacon`, `mise run doctor`, `CONTRIBUTING.md` | the inner loop and the ratchets | M0 |
| engine trace (every discovery decision, every validation round), goldens with CRLF variants, property tests, fuzz targets for every fail-closed parser, fixtures with fate tables, `rust-mutants explain` / `instrument --file` / `why-skipped`, runner contract tests, external-consumer contract test | seeing why the engine did what it did | M1 |
| runner trace v1 with `trace summary` and `trace diff`, diagnostics bundle, `--keep-temp` ledger, testkit (fixture repository builder, scripted workspace, `normalize_report`, helper subprocesses), report and help goldens, `xtask report-diff`, `njutest plan --why` | seeing why a run routed what it routed | M2 |
| scripted session, route events, `njutest explain`, accounting property tests, `mise run dogfood` | the runner on itself | M3 |
| evidence-store goldens, interruption injection, concurrent cache tests | reuse and resumption | M4 |
| `xtask proofaudit` (independent reimplementation of every proof layer), fixtures for probes and branch proofs, the kill-implies-infection soundness test | proofs before they ship | M5 |
| provider fakes with failure injection, repair rollback tests | providers and repairs | M6 |
| the nightly fuzz job | `deep-v1` | M7 |
| release consistency, install-surface job, release checklist | shipping | M8 |

## Benchmarks

`mise run bench` measures what the byte foundation, the pipeline, and the report cost: `splice`, `flatten`, and a mutant identity in the engine's `foundation` bench; discovery, instrumentation, cataloging, reading a coverage export, reading the cargo configuration of a ten-deep tree, walking a match of five hundred arms, and reading a file of `rust-mutants: skip` markers in its `pipeline` bench; the audit and the two projections in the runner.

They are observations, never gates.
Nothing fails when a number moves and no verdict depends on one — they exist so a person can answer "did that change make discovery slower" by looking rather than guessing, which is the same thing [ADR 0004](adr/0004-proof-layers-not-budgets.md) asks of a proof layer.
Measured on one machine, for scale rather than for comparison:
a 200-edit splice about 7 µs, flattening one function about 13 µs, one identity about 1.7 µs, auditing a 2000-target report about 3 µs, and writing that report about 450 µs as JSON and 650 µs as records.
Of the pipeline:
discovering a 2000-function file about 260 ms, instrumenting a 200-function one about 18 ms, cataloging its candidates about 32 ms, and reading a coverage export of 500 functions about 2.4 ms.

The harness is criterion with `harness = false` and a hand-written `main`:
`criterion_group!` generates an undocumented public function, and this workspace documents everything.

## Compilation-cache cleanup

A Wasmtime cache writer can outlive the test's last Engine.
A successful tree removal does not prove that this writer has ended.
`cargo xtask tidy -- <command>` owns a separate compilation-cache root until the producing process and group end.
Tests create compilation caches with `njutest_devkit::temporary::CacheDirectory::make`.
The helper verifies the parent's owner marker and retains no child cleanup destructor.
The parent removes its cache root once after producer completion and fails if removal is refused.
Tidy still refuses every entry left in the child temporary root, including marked entries.
The `unowned-cache-directory` lint rejects temporary paths passed to cache consumers.
It follows imported cache type names and local constructor aliases while preserving ordinary native command closures.
Synchronous test scratch remains test-owned and closes once without a quiet-period retry.
The engine shares the dependency-free `njutest-fixture-tree` filesystem policy with development tools.
The dependency gate allows that finite lower edge and refuses reverse engine, devkit, xtask and sealed-host edges.
The runtime helper remains unpublished and declares its surface as `unreleased`.

## Captured compiler refusals

A failed compiler process retains its original bounded stderr beside its Cargo messages.
`Attempt.stderr` and `Compiled::stderr()` expose that same capture to every diagnostic consumer.
`first_error_with_stderr` prefers the compiler's rendered error and otherwise reports the original stderr bytes through the lossless renderer.
A truly silent refusal explicitly says that no error message or stderr was captured.
The inherited message-only helper remains available for pure compatibility tests.
The `discarded-compiler-stderr` gate refuses its production use, including aliases, native branches and macro bodies.
It also refuses invented empty captures passed to the complete diagnostic API.
Nested `cargo xtask tidy` commands clear all four Cargo compiler-wrapper variables before a wrapper can retain an expiring temporary context.
The same actual owned runner observes output, reader failures and host waits on success and refusal paths.

Native gate dispatch uses `cargo xtask remote-check --machines <owned-fleet.toml>`.
The configured command keeps every native target, feature and suite flag.
The dispatcher queries existing commits through an owned domyjob script snapshot, transfers one owned Git bundle through a fresh domyjob source landing, and checks out the exact requested commit in the configured private remote worktree.
The local packet owner remains live until dispatch answers, and domyjob retains the remote job independently when its connection is interrupted.
Set a package-specific remote worktree and target directory; the fleet must never name another worker's target.

The published `njutest-process` library provides the common owned generation and group API used by the engine, test support and task runner.
Its public library surface participates through those actual compiler-checked consumers.
The retained inline encoding controls keep their original assertions in the remote integration test module, while production delivers complete script files.
On macOS, `lint:windows` requires `NJUTEST_WINDOWS_MACHINES` naming this supported native route because absent MSVC headers cannot establish a Rust lint result.
A transport control proves dispatch and input binding; only the retained actual Windows command result proves the native check.
