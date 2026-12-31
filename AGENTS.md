# Guidelines for AI Coding Agents

For docs how to use SpacetimeDSL and SpacetimeDB together, see [`DOCUMENTATION.md`](docs/DOCUMENTATION.md).

## Methodologies

### Self-Documenting Code

Code must be self-documenting through clear naming:

- **No abbreviations**: Use `InputOutput` not `Io`, `FileSystemWatcher` not `Watcher`, `DirectoryWalker` not `Walk`.
- **Descriptive identifiers**: Names should convey meaning without requiring comments.
- **One word per concept**: an *accessor* is only what **SpacetimeDB** calls one, such as the Rust name of a table or an index, while a column's methods are its getters, mut getters and setters, since both meanings meet in the same files.
- **No redundant comments**: Never document "how" — the code shows that. Only document "what" and "why" when not obvious from the code itself.
- **Remove comments that repeat the code**: A comment like `/// IO error.` above `Io(io::Error)` adds no value.
- **Don't document the past**: A comment states what the code does, never how it came to look that way. Drop "now fixed", "this used to panic", "the plan moved this here", etc. and every reference to the task, issue or review behind a change — git holds that history, and a comment repeating it goes stale the moment the next change lands. A leftover `todo!("Task 8 fills this in")` is worse than no comment at all: it names a step no reader of the code can look up.

### Test Driven Development

Red and green are **observations, not intentions**. A step is red once its failure has been read, and green once a gate has printed its success marker. Assuming either state is how a change lands broken.

#### Never invoke `cargo` directly

`x.ps1` is the only supported entry point: it runs each check with the packages, toolchains and flags that CI runs, such as the formatter's import settings on nightly. A workspace member builds and links on its own natively too, since **SpacetimeDB**'s system bindings ship native stubs, but a raw `cargo` command skips what `x.ps1` sets.

#### The two gates

`.\x.ps1 unit-test` runs the snapshot harness (`derive`), the diagnostics harness (`compile-tests`) and the runtime groups natively (`examples/test`), each in a database of its own. It reports its own result honestly, so filter it rather than reading it whole:

```powershell
.\x.ps1 unit-test 2>&1 | Select-String -Pattern "test result:|FAILED|^error|^warning: " | Select-Object -First 20
```

The native runs need **SpacetimeDB**'s engine and datastore, which its `test-utils` feature builds: with 2.19.0, about 275 crates instead of about 100, a cold build of the test binary of 1 min 13 s on 16 cores and a binary of about 100 MB, while the groups run in 1.43 s.

They stay, since they run everything that the DSL generates, each group in a database of its own, and only they show where **SpacetimeDB**'s native contexts differ from a server's, such as the view contexts that `read_only_database_and_environment_of` in `src/as_view_context.rs` works around.

`.\x.ps1 test` waits for the local server, publishes the example modules to it and runs the `tester` reducer. It fails on its own: every `spacetime` command is checked, and the run fails unless the logs contain the reducer's success marker `Test executed successfully`, and unless the greetings of the test module's outbox reach the receiver module within its deadline. A failed run deletes the modules it published. `gen-x.sh` writes the steps of this case once per shell; a Rust program that both scripts call would hold them once, which is left for later. Its exit code is the signal:

```powershell
$output = .\x.ps1 test 2>&1 | Out-String
if ($LASTEXITCODE -eq 0) {
    "PASSED"
} else {
    "FAILED - relevant output:"
    $output -split "`n" | Select-String -Pattern "^error|-->|panic|should|failed" | Select-Object -First 30
}
```

Exit code 0 is enough. Only when it is not does the output need reading, and then only the lines that carry a diagnostic.

#### Which of the three test kinds to write

Start from what the change does to the DSL's input:

| The change …                                     | Test kind                              |
| ------------------------------------------------ | -------------------------------------- |
| rejects an input                                 | Diagnostics — `compile-tests/tests/ui` |
| changes what is generated for an accepted input  | Snapshot — `derive/tests/fixtures`     |
| changes what the generated code does at run time | Runtime — `examples/test/src`          |

Most generator work needs two of them and a whole feature needs all three, because each kind is blind to what the next one sees. Write the cheapest kind that can fail for the reason under test, then add the kinds its blind spots require — never substitute a cheap one for a blind spot.

**Diagnostics — `compile-tests/tests/ui/<case>.rs` + `<case>.stderr`**

Every input the DSL rejects. The pair pins the message *and* the span it underlines, so a message that points at the wrong token is a failing test rather than a silent regression.

- `trybuild` globs the directory — a new file needs no registration.
- One rejection per file, named after the rejection.
- A fixture is valid except for the one rejection it pins: applying the fix its diagnostic suggests leaves a program that compiles. Write the companions that fix relies on — a `#[spacetimedsl::hook]` function, an `impl DefaultSingleton`, the module of the table on the other side of a foreign key — into the fixture up front.
- Leave out only what would be a rejection of its own before the fix, such as the marker column a table gains together with `method(soft_delete = true)`. That belongs to the fix; writing it up front would hide a second rejection behind the first.
- Anything beyond the fix's companions stays out. It pulls in unrelated rejections that fire first and mask the one being pinned.
- A rejected `#[dsl]` emits the error and, when it is a struct with `#[spacetimedb::table]`, the struct, but nothing it generates. Every `#[foreign_key]` and `#[referenced_by]` of another table which depends on it then reports one gate error, that the rejected table has to be fixed first, and nothing else does: the other tables reach it only through its table type, which is missing then, and rustc reports nothing about a missing item of a module with a `compile_error!`. These follow-on errors stay in the `.stderr`, and the fixture's `//!` comment names where they come from in one sentence.
- When one rule has several shapes, each shape gets its own file and each message names everything its fix removes. `soft_delete_method_on_singleton`, `soft_delete_method_with_marker_column_on_singleton` and `marker_column_on_singleton` are one rule in three shapes.
- Blind spot: says nothing whatsoever about input the DSL accepts.

**Snapshot — `derive/tests/fixtures/<fixture>.rs` → `derive/tests/snapshots/<fixture>/<Struct>/*.snap`**

What the macro emits for input it accepts. Register the fixture with a test named after it in `derive/src/characterization_tests.rs`:

```rust
#[test]
fn soft_delete_flag() {
    snapshot_fixture("soft_delete_flag");
}
```

`every_fixture_is_registered_under_its_own_name` fails for a fixture without a test, a test without a fixture, and a snapshot directory without a fixture.

- Blind spot: the harness diffs token streams and never feeds them to a compiler. Generated code can be snapshot-green and not build.
- Blind spot: an accepted snapshot is only as correct as the reading that accepted it. Green afterwards means *unchanged*, not *right* — which is why the `git diff` is the real test and rubber-stamping it defeats the whole corpus.
- Name a fixture after the one shape it pins. Let it carry a second shape only when the subject needs both at once — a cascade fixture covering both marker shapes is honest, because the cascade needs a referenced table and a referencing one anyway.

**Runtime — `examples/test/src`**

The gate that compiles, links and runs generated code: natively in `unit-test`, each group in a database of its own through **SpacetimeDB**'s `TestContext`, and in `test` against a real **SpacetimeDB** server. Put tables which belong together in a file of their own, with their hooks and a `pub(crate) fn run_tests` holding their assertions, and add it to the `test_groups!` list in `lib.rs`, which gives it its native test as well. Return `Err(String)` naming what should have happened. On the server, the `tester` reducer runs every group, also after one failed, and reports all failures together.

- On the server, the groups share one database, so a count a group asserts is relative to a count it took before its act, never absolute.
- Natively, the sender is `Identity::ZERO` without a connection id, the clock stands at the Unix epoch and the random generator has a fixed seed, unless a test sets them, so only the server run tells how a group that depends on them behaves there.

- Use it for what no token stream can show: a value actually written, a cascade actually reaching a row, an operation actually being idempotent.
- Blind spot: it is one **SpacetimeDB** module, so table and accessor names are global across all of its files and collide.
- Blind spot: the assertions sit in the module of their tables, where private items are in reach, so they still compile when a generated item they call has lost its `pub`. Only the snapshots pin that visibility.
- Blind spot: a failure points at a reducer line, not at the generator that caused it.

When this gate catches something the other two could not, add the missing cheap test in the same commit. A `?` inside a generated cascade compiled fine as tokens and failed only here; the fixture corpus had no case pairing that marker shape with a cascade, so one was added rather than leaving the next regression to the slowest gate.

#### A test that cannot run is not a test

Before trusting a new test, confirm the harness executes it. A `#[cfg(test)] mod tests` in the root crate, for example, is never run by `.\x.ps1 unit-test` — it would pass by never executing. Prefer an observable the existing harnesses already watch: a snapshot, a `.stderr` file, or an assertion in the `tester` reducer.

#### Read the failure, not just the fact of it

Red has to fail for the reason under test. A new `compile-tests/tests/ui` case that fails because a keyword is unknown is red for the right reason; one that fails because the fixture is malformed is not, and it will go green for the wrong one. Read the failure text before writing the implementation, not just the word `FAILED`.

#### Regenerating the recorded output

Snapshots and diagnostics have separate switches, and neither affects the other. A change that moves both regenerates both:

```powershell
$env:INSTA_FORCE_UPDATE = "1"
.\x.ps1 unit-test
$env:INSTA_FORCE_UPDATE = $null
git diff derive/tests/snapshots
```

```powershell
$env:TRYBUILD = "overwrite"
.\x.ps1 unit-test
$env:TRYBUILD = $null
git diff compile-tests/tests/ui
```

Insta and Trybuild will rewrite all files and you will see that many files only change by line ending: Use `git add .` rather than writing a command to `git checkout` every one of these to their previous state one by one in a loop; the line endings are automatically handled by git.

Accepting `*.snap.new` files one batch at a time costs a whole harness run per moved snapshot, because `insta` reports only the first failing assertion per test function. `INSTA_FORCE_UPDATE` writes every snapshot in place in one run and drops `insta`'s scratch `assertion_line:` metadata by itself.

**Read the `git diff` before committing it.** A recorded output is the only record of what the generator emits, and the diff shows exactly what moved against the last commit. Revert anything unexpected with `git checkout -- <path>` rather than committing it.

#### Green includes the formatter

`.\x.ps1 format` runs `cargo fmt` on the nightly toolchain, whose unstable options merge the imports into one `use` item, and `clippy --fix`. Anything it rewrites is a finding to review and commit, not a pass. A task is done when a second run changes nothing.

`.\x.ps1 lint` checks the formatting and runs clippy over the whole workspace with warnings denied, changing no file. It is the command CI runs, so it must exit 0 before a task counts as done. It checks the formatting with the pinned toolchain, the one CI installs, so it does not check how the imports are grouped.

Markdown has no command of `x.ps1`: each changed Markdown file goes through `markdownlint-cli2 --fix <file>`, which formats it and reports what it couldn't fix, and through `./format-tables.sh <file>`, which aligns the pipes of its tables.

#### The guide's examples compile

Nothing compiles the Rust examples of `docs/DOCUMENTATION.md`, so a new or changed one gets compiled in a throwaway module against the workspace's crates before it goes in.

Otherwise, a signature that doesn't compile stays unnoticed until a module copies it.

### The DSL's Input

#### What it accepts

Every input that **SpacetimeDB** accepts, the DSL accepts too, unless it can't work, such as an update of an outbox's row, which it then refuses with a diagnostic that names the fix.

A refusal is no way out of supporting what **SpacetimeDB** accepts, which is why a `#[unique]` column that an `index(...)` over the same column pairs with gets its DSL methods.

A table that compiles keeps the names of its DSL methods, unless a change of what they do renames them, with a note in [`docs/MIGRATION.md`](docs/MIGRATION.md).

#### Renaming an argument

An argument of `#[spacetimedsl::dsl]` that gets a new name keeps its old form working, with a compiler warning at its key that names the new one, until a later release removes it, as `plural_name` and `unique_index(name = ...)` do through `deprecation_warning` in `derive-input/src/internal/dsl/accessor.rs`.

A deprecation that only the docs announce reaches only the readers of the migration notes, so the compiler shows it.

The repository's own code writes only the new form, apart from the tests that pin the warning.

The API of `spacetimedsl_derive-input`, which crates rather than modules use, gets renamed outright, with a note in `docs/MIGRATION.md`.

### Following SpacetimeDB

#### When it has a bug

A bug of **SpacetimeDB** that breaks what SpacetimeDSL offers gets a workaround in SpacetimeDSL's runtime, whose comment links the upstream issue and says that the workaround goes once a **SpacetimeDB** release has the fix, as `read_only_database_and_environment_of` in `src/as_view_context.rs` does.

Upstream, it gets an issue and a pull request on **SpacetimeDB**'s `master`, whose first commit is a test that fails without the fix, and whose second is the fix.

An end-to-end branch of this repository takes `spacetimedb` from a fork's branch that carries the fix on the released version, drops the workaround and runs the gates, and it goes once the fix is released.

SpacetimeDSL itself never depends on a fork, since a crate on crates.io depends only on published crates.

A bug that breaks only **SpacetimeDB**'s own API, such as one of `TestContext`, gets no workaround, but a limit in the guide that links its issue.

#### Upgrading it

`spacetimedb` and `spacetime-bindings-macro-input` move together, both pinned with `=` in the root `Cargo.toml`, since `#[spacetimedsl::dsl]` parses `#[spacetimedb::table]` through the input crate, and an older one refuses what a newer **SpacetimeDB** accepts.

The pin keeps a module on SpacetimeDSL from using a newer **SpacetimeDB** anywhere until SpacetimeDSL upgrades, so an upgrade comes with a release of SpacetimeDSL:

- Its version moves in the root `Cargo.toml`, in its `[package]` and in the pins of the workspace's crates, in the `version` of every other manifest, in the installation snippets of `README.md`, `docs/DOCUMENTATION.md` and `examples/complete/docs/spacetimedsl/Summary.md`, and in the guide's header.
- The guide's mentions of **SpacetimeDB**'s version move too: its header, its links to docs.rs and to **SpacetimeDB**'s sources, and its `test-utils` snippet.
- The recorded outputs get regenerated, as "Regenerating the recorded output" says, since some `.stderr` files quote **SpacetimeDB**'s sources, and so do the receiver module's bindings, through `.\x.ps1 bindings`, since they hold the type checks that the test module's outbox calls.
- `docs/MIGRATION.md` gets a section, which tells a module to move a requirement of `spacetimedb` that leaves out the new version, with a note for every public field that the API of `spacetimedsl_derive-input` gains, for the crates that destructure its types.
- `.\x.ps1 test` runs against a local server of the new version, which `spacetime version upgrade` installs, while CI installs the latest **SpacetimeDB** on each run.
