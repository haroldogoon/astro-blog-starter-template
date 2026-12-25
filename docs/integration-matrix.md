# Integration matrix

Snapshot 2026-12-25. Labels are defined in the [feasibility study](feasibility-study.md).

## 1. Decisions

| Component | Role | Action | How it connects | Licence effect |
|---|---|---|---|---|
| [eternal-ring-recomp](https://github.com/daveleone/eternal-ring-recomp) `r5900`, `formats`, `recomp` | Decode, load, translate | **Extend** (provisional, decided by the M1 comparison) | Rust crates at a pinned commit | MIT: keep notices |
| eternal-ring-recomp `runtime` | Graphics, audio, OS layer | **Extend** after splitting out game-specific code | Rust crate | MIT; provenance audit needed |
| [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp) | Fallback core with broader hardware coverage | **Compare**, then keep as fallback | Command line, then C++ library | MIT |
| [relift](https://github.com/USA-RedDragon/relift) | Independent second translation | **Integrate** for cross-checking | Command line | MIT |
| [BozoEngine](https://github.com/TheBozos/BozoEngine) | Library-level replacement and netplay design | **Study**, reuse selectively | Source, with notices | MIT |
| [ps2kit](https://github.com/vs-sr-dev/ps2kit) | Differential-test design, reference interpreter | **Reuse/extend** | Python process | MIT |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) + [EE extension](https://github.com/chaoticgd/ghidra-emotionengine-reloaded) | Interactive analysis | **Integrate** | Headless script to JSON | Apache-2.0 |
| [rabbitizer](https://github.com/Decompollaborate/rabbitizer) | Second decoder | **Reuse** | Rust binding | MIT |
| [ccc](https://github.com/chaoticgd/ccc) | Debug symbols | **Integrate** | `stdump` JSON | MIT |
| [objdiff](https://github.com/encounter/objdiff), [decomp-compat-kit](https://github.com/JessiGodsibb/decomp-compat-kit) | Byte matching and naming | **Integrate**, optional | Command line | Permissive |
| [ps2autotests](https://github.com/unknownbrackets/ps2autotests) | Hardware-verified tests | **Reuse** | Fetched at a pinned commit | ISC |
| [PCSX2](https://github.com/PCSX2/pcsx2), [Watson](https://github.com/JeanxPereira/Watson) | Behaviour reference | **Integrate as a separate process** | PINE socket, MCP, files | GPL: do not link or copy |
| [PS2Recomp](https://github.com/ran-j/PS2Recomp), [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) | Comparison only | **Separate process** | Command line | GPL: do not link or copy |
| LLVM/clang | Compile generated C | **Reuse** | Command line | Apache-2.0 with exception |
| [REA](https://github.com/morluto/rea) / REE | AI-facing evidence front end | **Optional, later** | MCP adapter; upstream R5900 profile | MIT |
| [OpenGOAL](https://github.com/open-goal/jak-project) | Design lessons | **Study only** | None | ISC |
| [Remill](https://github.com/lifting-bits/remill) | Lifting | **Reject** | None | No R5900 |

## 2. Capability comparison

● yes, ◐ partial, ○ no, – not applicable. Based on source and documentation, not on test runs.

| Capability | REE/REA | Ghidra + EE | PS2Recomp | web-recomp | BozoEngine | eternal-ring | relift | PCSX2 |
|---|---|---|---|---|---|---|---|---|
| Accepts PS2 ELF | ○ | ● | ● | ● | ● | ● | ● | ● |
| Reads ISO | ◐ REA only | ○ | ○ | ● | ● | ● | ○ | ● |
| Readable decompilation | via tools | ● | ○ | ○ | ○ | ○ | ○ | ○ |
| Ahead-of-time native code | ○ | ○ | ● | ● | ● | ● | ● | ○ |
| VU1 graphics programs | ○ | ○ | ◐ | ● | ◐ replaced | ● | ○ | ● |
| Graphics output | – | – | ◐ | ● | ● | ● | ○ | ● |
| Works across many games | – | ● | ● | ◐ | ◐ | ○ | ○ | ● |
| Reusable IR | ○ | P-code | ○ | ○ | ○ | ○ | ● | internal |
| Per-function behaviour check | ○ | ○ | ○ | ○ | ◐ | ◐ tests | ◐ | – |
| Rust core | ○ | ○ | ○ | ○ | ○ | ● | ● | ○ |
| Permissive licence | ● | ● | ○ | ● | ● | ● | ● | ○ |

◐ in the last three behaviour cells means tests or checks exist inside the project, but not as a reusable workflow for replacing functions.

## 3. Could REE be the orchestration layer?

| Need | REE/REA today | Result |
|---|---|---|
| Load an R5900 executable | Rejected by the MIPS profile [V] | Blocker |
| Evidence and provenance records | Present [V] | Good fit |
| Agent and MCP interface | Present [V] | Good fit |
| Reconstruction tracking | Present ("obligation ledgers") [V] | Worth borrowing |
| Overlays, VU code, PS2 assets | Not found [V] | Missing |
| Recompile, build, run, compare | Not found [V] | Missing |
| Deterministic batch builds | Designed for investigation [I] | Weak fit |

**Conclusion: no.** Making it central would put a large, fast-changing TypeScript product beneath a Rust build pipeline while supplying none of the PS2-specific parts.

## 4. Rust or not?

| Part | Language | Reason |
|---|---|---|
| Workbench, database, adapters, test harness | Rust | New code; good fit |
| Translator and runtime core | Rust | An MIT Rust implementation exists |
| Bulk translated code | **C, compiled by clang** | Upstream reports that generated Rust compiles slowly and that it needs clang's 128-bit and vector types [C] |
| Hand-reconstructed functions | Rust or C | Either works through the C ABI; C is easier when starting from an existing decompilation |
| Ghidra export | Java or Python | Ghidra's own scripting environment |
| Emulator reference | Existing C++ | Never rewrite it |

## 5. Build requirements (from documentation, not tested)

| Component | Needs |
|---|---|
| eternal-ring-recomp | Rust, clang; optional ffmpeg |
| BozoEngine | GCC/MinGW UCRT64 on Windows |
| PS2Recomp | CMake and C++20; MSVC-centred |
| Ghidra extension | A Ghidra version matching the release; builds seen for 12.1 and 12.2 |
| REA with Ghidra | Exactly Ghidra 12.2 |
| PCSX2 | User-supplied BIOS |

## 6. Licence boundary

- **Permissive zone:** our code plus MIT, ISC, Apache-2.0 and Zlib components, with notices retained.
- **GPL zone:** separate programs that exchange files or socket messages. No headers, tables or code cross over.
- **User zone:** the disc, BIOS, extracted assets, generated C and the resulting game binary. These stay on the user's machine and are never committed or distributed.

Process separation is the conventional way to keep GPL tools apart, but whether a combination is a single work is a legal question. Get advice before a public release.
