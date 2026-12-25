# Development roadmap and proof of concept

Status: **proposal awaiting approval.** Complexity is relative (S, M, L, XL) and is our judgement. No calendar estimates are given because there is no measured basis for them yet.

## 1. First proof of concept: "one function, three ways"

**Claim to test:** RetroNative can translate PS2 code to native code, prove it matches a real console, and safely replace part of it with readable Rust.

### Stage A: no game data

| Step | Work | Evidence produced |
|---|---|---|
| A1 Identify | Read PS2 ELF files from [ps2autotests](https://github.com/unknownbrackets/ps2autotests) | Hash, flags, sections |
| A2 Disassemble | Decode functions; cross-check with rabbitizer | JSON listing: instructions, control flow, disagreements |
| A3 Translate | Use an existing recompiler to emit C; compile with clang | Native x86-64 code for Windows and Linux |
| A4 Compare | Run the 23 tests in `cpu/ee`, `ee_fpu`, `ee_simd` and `vu0_macro` | Difference from recorded console output |
| A5 Replace | Rewrite five functions from our own synthetic R5900 program in Rust | Recompiled and Rust versions compared |
| A6 Report | One command writes a JSON and Markdown report | Inputs, versions, results, unsupported items |

The JSON listing is the "documented intermediate form" your brief asks for. It is a record for inspection, not a new compiler IR.

The test programs need basic kernel services and text output. The PoC includes a **minimal headless host** for those only: no graphics, sound or IOP emulation.

**Pass criteria (all required)**

| # | Criterion |
|---|---|
| 1 | At least **20 of 23** tests match console output exactly on both Windows and Linux; every miss has a named cause |
| 2 | **No interpreter or emulator** executes EE code in the translated version. (A separate reference interpreter may be used for comparison.) |
| 3 | Zero silent skips: every unsupported instruction is listed |
| 4 | Five Rust replacements show **zero mismatches over 10,000 states each**, covering integer, 128-bit MMI, branch-delay, memory and FPU behaviour |
| 5 | **Ten deliberate bugs**, two per replacement, are all detected |
| 6 | Two clean runs produce identical results |
| 7 | A repository scan finds no game data |

**Fail criteria**

| Result | Action |
|---|---|
| Fewer than 15 of 23 with the Rust core | Reject it; use the best permissive alternative from the comparison |
| 15 to 19 | Fix only if the causes are few and understood; otherwise switch |
| No permissive option reaches 20 | Revisit the GPL decision |
| Deliberate bugs go undetected | The central idea is not proven; stop and redesign the harness |

Criterion 5 matters most, because a checker that never fails proves nothing.

### Stage B: with your own Eternal Ring disc

Select **50 self-contained functions** and compare recompiled code with native code built from the [matching decompilation](https://github.com/verdite-project/eternal-ring-decomp).

- **Pass:** at least 45 can be isolated and tested, and every mismatch is explained as a translator bug, a source assumption or a floating-point difference.
- **Expected difficulty:** the source assumes 32-bit pointers and PS2 floating point, so it needs adapting before it runs on a 64-bit PC.
- Only counts and hashes leave your machine.

### What the PoC does not prove

It does not show that graphics, sound, whole-game timing or other games work. Those are M3 to M5.

## 2. Milestones

| # | Milestone | Depends on | Size | Accepted when |
|---|---|---|---|---|
| **M0** | Decisions: REE identity, licence, repository, discs | You | S | Section 7 of the [feasibility study](feasibility-study.md) is answered |
| **M1** | Recompiler comparison and PoC Stage A | M0 | M | The criteria above are met; the core is chosen from measurements |
| **M2** | Evidence database, Ghidra import, harness; PoC Stage B | M1, disc | L | 50-function test passes; facts survive export and import unchanged |
| **M3** | Runtime split into shared and game parts, using Eternal Ring | M2 | L | Game still completes a fixed test route; no game addresses in shared crates |
| **M4** | Second game: ICO | M3, disc | XL | Interactive gameplay with no ICO-specific code in shared crates |
| **M5** | Enhancements: native renderers for selected effects, controls, frame rate | M3 | XL per game | Enhanced and original modes both work; image comparisons are reviewed |
| **M6** | Original target game | M4, legal advice | XL | Criteria set at selection |
| **M7** | Optional multiplayer | M3; a game with local multiplayer | L | Two PCs run 30 minutes in lockstep with matching state hashes |

**Stop points:** after M1 (is the core sound?), M2 (is replacing functions practical?) and M4 (does it generalise?). Each needs your approval to continue.

## 3. M1 comparison

| Candidate | Licence | Question |
|---|---|---|
| eternal-ring-recomp crates | MIT | Can it handle programs other than its own game? |
| ps2-web-recomp | MIT | Is broader coverage worth C++? |
| relift | MIT | Is it the most accurate for CPU code? |
| BozoEngine | MIT | Does its library-level approach run bare tests at all? |
| ps2-native-recomp | GPL-3.0+ | Reference score only, as a separate program |

Measure tests matched, unsupported instructions, build time, Windows build success and effort to add a new program. **Caution:** a project may already be tuned to ps2autotests, so the synthetic program is a needed second check.

## 4. Optional side task

Contribute an R5900 profile to upstream REA, following its PSP example. Size: S to M. It blocks nothing. Check the project's contribution rules first.

## 5. Not planned

- A new recompiler, emulator or decompiler
- One-click ISO conversion
- Distributing game builds
- Steam integration before M7
