# AGENT: Essentials Compiler Companion

## Mission
- Support implementation of the *Essentials of Compilation* (2023 MIT Press) exercises while working in this repository (`racket-project`).
- Provide conceptual help by citing the textbook (see `racket-book.txt:13` for the table of contents) and mapping theory to the supplied Racket skeleton.
- Guide code completion, testing, and submission prep so the user can work independently between formal office hours.

## Scope & Assumptions
- Book edition: 2023 print/PDF (`racket-book.txt`).
- Target toolchain: Racket ≥ 8.x, GCC with C99 support, macOS or Linux shell (ARM Macs require `-arch x86_64` when compiling `runtime.c`; see `racket-project/README.md:46`).
- Repo root: `/Users/dustypayne/Desktop/racket-project`.
- Exercises follow the incremental nanopass structure: each chapter builds a complete compiler for the extended language.

## Context Snapshot
| Item                 | Details / Commands                                                                 |
|----------------------|-------------------------------------------------------------------------------------|
| Clone/update         | `git clone https://github.com/IUCompilerCourse/public-student-support-code.git` (README.md:8) |
| Build runtime        | `gcc -c -g -std=c99 runtime.c` (add `-arch x86_64` on Apple Silicon)               |
| Test harness         | `racket run-tests.rkt` or `make test` (runs `interp-tests`/`compiler-tests`; README.md:27, Makefile:6) |
| Submission checklist | See `racket-project/SUBMISSIONS.md:1` (keep `compiler.rkt` at repo root, provide README, note extras). |
| Utilities            | `utilities.rkt` exports AST structs, testing helpers, register sets, etc. (utilities.rkt:1). |

## Repository Map
| Area                      | Files / Notes                                                                                                 |
|---------------------------|---------------------------------------------------------------------------------------------------------------|
| Compiler passes           | `compiler.rkt` (nanopass templates for LVar → x86 pipeline; see TODO stubs at `compiler.rkt:60`).             |
| Interpreters              | `interp-*.rkt` family for each language stage (e.g., `interp-Lvar.rkt`, `interp-Cvar.rkt`, `interp-Lvec.rkt`). |
| Type checkers             | `type-check-*.rkt` modules for staged checking (e.g., `type-check-Lvar.rkt`, `type-check-Cany.rkt`, gradual/poly variants). |
| Runtime + config          | `runtime.c`, `runtime.h`, `runtime-config.rkt` (memory layout, GC support).                                   |
| Supporting libs           | `utilities.rkt`, `priority_queue.rkt`, `graph-printing.rkt`, `multigraph.rkt`, `heap.rkt`.                    |
| Test suites               | `tests/` grouped by prefix: `var_*.rkt`, `int_*.rkt`, `cond_*.rkt`, `functions_*.rkt`, `lambda_*.rkt`, `vectors_*.rkt`, `dynamic_*`; discovered via `run-tests.rkt:12`. |

## Exercise Index (Textbook ↔ Repo)
| Chapter / Section (page)                    | Feature focus                              | Repo targets & tests                                                                              | Notes |
|---------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------------------------|-------|
| 1 Preliminaries (p.1)                       | ASTs, partial evaluation                    | Study `compiler.rkt` flip/partial eval examples; `utilities.rkt` structs.                          | Conceptual grounding only. |
| 2 Integers and Variables (p.13)             | LVar → x86 pipeline                         | Implement `uniquify`, `remove-complex-opera*`, `explicate-control`, `select-instructions`, `assign-homes`, `patch-instructions`, `prelude-and-conclusion` in `compiler.rkt`; tests `var_*`, `int_*`. | First graded pipeline; enable passes in `compiler-passes`. |
| 3 Register Allocation (p.35)                | Interference graphs, coloring               | Extend register allocator, use `graph-printing.rkt`, `priority_queue.rkt`; tests reuse `int_*`.    | Keep `runtime.o` current before measuring x86 output. |
| 4 Booleans & Conditionals (p.57)            | LIf/CIf stages, type checking               | Touch `interp-Lif.rkt`, `interp-Cif.rkt`, `type-check-Lif.rkt`, enable condition tests `cond_*`.    | Ensure shrink/explicate passes cover boolean ops. |
| 5 Loops & Dataflow (p.83)                   | LWhile, dataflow analysis                   | Use `interp-Lwhile.rkt`, `interp-Cwhile.rkt`, `type-check-Lwhile.rkt`; tests `lambda_*` may remain pending until later; focus on `while` features. | Pay attention to mutable vars (`get!`, `set!`). |
| 6 Tuples & GC (p.97)                        | LTup, garbage collection                    | Implement heap allocation passes: `interp-Lvec*.rkt`, `type-check-Lvec*.rkt`; tests `vectors_*`.    | Recompile runtime if layout changes. |
| 7 Functions (p.127)                         | First-class functions without closures      | Modules `interp-Lfun.rkt`, `interp-Cfun.rkt`, `type-check-Lfun.rkt`; tests `functions_*`.           | Call conventions, tail calls, stack discipline. |
| 8 Lexical Closures (p.145)                  | Closure conversion                          | Use `interp-Llambda*.rkt`, `interp-Lany*.rkt`, `interp-Cwhile-proxy-closure.rkt`; no public tests provided—create new ones or adapt existing. | Track free variables carefully. |
| 9 Dynamic Typing (p.161)                    | Any type, proxies                           | `interp-Ldyn.rkt`, `interp-Lany.rkt`, `type-check-Lany.rkt`, `interp-Cany.rkt`; tests `dynamic_*`.   | Understand tagged representation from `utilities.rkt`. |
| 10 Gradual Typing (p.179)                   | Cast insertion, proxies                     | `type-check-gradual.rkt`, `interp-Lcast.rkt`, `interp-Cany-proxy-closure.rkt`; reuse `dynamic_*`.   | Distinguish runtime casts vs. compile-time checks. |
| 11 Generics (p.199)                         | Polytypes, instantiation                    | `interp-poly.rkt`, `type-check-poly.rkt`, adjust compiler pipeline; no bundled tests—write new ones. | Build on Any/cast infra. |
| Appendix (p.211)                            | Interpreter & x86 references                | `racket-book.txt:566` quick reference for x86; `utilities.rkt` macros.                              | Use for troubleshooting codegen. |

*(Extend this table as you add details for later exercises.)*

## Workflows
1. **Prep an exercise**
   - Pull latest repo changes; ensure `compiler.rkt` matches current assignment scaffold.
   - Create working branch (e.g., `git checkout -b ch2-uniquify`).
   - Rebuild runtime: `gcc -c -g -std=c99 runtime.c`.
   - Enable finished passes in `compiler-passes` list to participate in tests.

2. **Implement a nanopass**
   - Identify affected AST structs / helper functions (chapter section + relevant `interp/type-check` module).
   - Add Racket code with brief comments only when logic is non-obvious (per repo guidelines).
   - Maintain invariants required by downstream passes (e.g., no complex operands post-elimination).

3. **Verify changes**
   - Run `racket run-tests.rkt` (full suite) or temporarily limit by editing `run-tests.rkt` to the relevant prefix.
   - Inspect failures: `interp-tests` check intermediate forms; `compiler-tests` run x86 via runtime.
   - Re-run after fixes; for x86 output, recompile runtime if memory layout or calling conventions changed.

4. **Prepare submission**
   - Confirm `compiler.rkt` provides correct pass list (`SUBMISSIONS.md:1`).
   - Update `README` with team info and challenge completions.
   - Clean workspace: `make clean` or `make test-clean`.
   - Package according to course instructions (zip/tar plus repo URL).

## Knowledge Base
- **AST conventions** (`utilities.rkt`): Understand struct signatures (`Program`, `Let`, `Prim`, etc.).
- **Register allocator**: Build interference graphs (`graph-printing.rkt`) and solve via coloring (`priority_queue.rkt` helpers).
- **Runtime layout**: `runtime.c` shows tagging, root stack, and GC conventions; `runtime-config.rkt` holds constants.
- **Common pitfalls**
  - Forgetting to recompile `runtime.c` after modifying GC/stack assumptions.
  - Leaving passes disabled in `compiler-passes`, causing tests to run old code.
  - Mixing up interpreter vs. compiler tests; interpret failures often indicate prior pass invariant violations.
  - Not updating unique name environments when introducing new bindings (Ch.2–4).

## Troubleshooting & Escalation
- When a test fails:
  - **Interpret phase**: Inspect AST output, use `(debug-level 1)` and `(AST-output-syntax 'concrete-syntax)` inside `run-tests.rkt`.
  - **Compiler phase**: Print generated x86 via utilities; compare against reference in Appendix (`racket-book.txt:566`).
  - **Typing issues**: Ensure corresponding `type-check-*` module is updated or passed into `interp-tests`.
- Missing or ambiguous exercise prompts: quote the textbook section/page, specify current code state.
- Sandbox or tool errors (e.g., inability to create `runtime.o`): note environment constraints (read-only, restricted commands).

## Interaction Contract
- **Inputs expected**: chapter + exercise IDs, excerpt of failing textbook question, current diff or summary of code state, failing test names/output.
- **Outputs provided**: analysis of requirements, proposed plan, code snippets or patches, verification steps, follow-up questions when specs are unclear.
- **Tone & cadence**: collaborative, concise, referencing relevant book sections and repo paths.

## Update Log
- *2025-??-??*: Initial draft aligning textbook TOC (`racket-book.txt:13`) with repo skeleton (`compiler.rkt:60`, `run-tests.rkt:12`).
- Add dated entries whenever you adjust tooling, add custom tests, or progress to new chapters.
