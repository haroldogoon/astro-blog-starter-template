# Prior-art review

Snapshot 2026-12-25. Evidence labels are defined in the [feasibility study](feasibility-study.md). Source links are pinned to the commit inspected. Nothing was executed.

## 1. Main finding

PS2 static recompilation grew very quickly between October and December 2026. Most projects below are under three months old. They are real, but their compatibility claims are self-reported and long-term maintenance is unproven.

## 2. PS2 static recompilers

| Project | Language / licence | Created | Approach | Main limitation |
|---|---|---|---|---|
| [PS2Recomp](https://github.com/ran-j/PS2Recomp) | C++20, GPL-3.0 | 2025-04 | Ghidra export to config to C++ | README says VU/GS performance is "very bad" and emulation is partial [C] |
| [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp) | C++, **MIT** | 2026-10 | ISO to WebAssembly or native; WebGPU graphics; IOP interpreter | Broad but young [V/C] |
| [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) | C++, GPL-3.0-or-later | 2026-10 | Native fork of the above; optional PCSX2 graphics code | GPL; four titles recorded as played start to end [C] |
| [BozoEngine](https://github.com/TheBozos/BozoEngine) | C++20, **MIT** | 2026-11 | Replaces Sony library calls rather than hardware; has netplay | Per-game work; some VU0 code is title-specific [V] |
| [eternal-ring-recomp](https://github.com/daveleone/eternal-ring-recomp) | **Rust, MIT** | 2026-12 | EE to C, VU1 to Rust; wgpu runtime | One game; one author; runtime contains game addresses [V] |
| [relift](https://github.com/USA-RedDragon/relift) | **Rust, MIT** | 2026-11 | True IR; instruction semantics generated from formal models | EE only: no GS, VU micro mode, DMA or IOP [V] |
| [ps2kit](https://github.com/vs-sr-dev/ps2kit) | Python/C++, MIT | 2026-10 | Recompiler plus reference interpreter and differential tester | One author; one main game [V] |
| [ico-recomp](https://github.com/nathanialf/ico-recomp) | C++, MIT | 2026 | One game; paraLLEl-GS renderer | Pre-alpha; boots and plays with sound, not completed [C] |

**ps2-native-recomp** claims 100 games run as far as tested, 35 without per-game work, four (including God of War II) played from start to end, and that all 55 ps2autotests match the console; another line in its README says 54 of 55. [C]

### eternal-ring-recomp in detail

- **Clean separation:** the [`r5900`](https://github.com/daveleone/eternal-ring-recomp/tree/591d81dce114feefd97fc0c71cd14432b91e9ed5/crates/r5900) (decoder), [`formats`](https://github.com/daveleone/eternal-ring-recomp/tree/591d81dce114feefd97fc0c71cd14432b91e9ed5/crates/formats) (ISO/ELF/IRX) and [`recomp`](https://github.com/daveleone/eternal-ring-recomp/tree/591d81dce114feefd97fc0c71cd14432b91e9ed5/crates/recomp) (translator) crates do not depend on the game or runtime. [V]
- **Small ABI:** a [CPU context](https://github.com/daveleone/eternal-ring-recomp/blob/591d81dce114feefd97fc0c71cd14432b91e9ed5/include/ps2ctx.h) with checked offsets and [16 `rt_*` calls](https://github.com/daveleone/eternal-ring-recomp/blob/591d81dce114feefd97fc0c71cd14432b91e9ed5/include/ps2recomp.h). [V]
- **Tested without game data:** instruction tests for integer, FPU, MMI and VU0, with CI on Windows and Linux. [V: files exist; not run]
- **Not general yet:** the runtime includes game-specific addresses in, for example, `player.rs`, `pause_menu.rs` and `widescreen_ui.rs`. [V]
- **Author claim:** playable from start to finish with no untranslated instructions. [C]
- **Provenance to audit:** some comments cite PCSX2 as the source of hardware values. [V] No copied code was identified, but no code-similarity audit was performed.

## 3. Native-port precedent: OpenGOAL

[open-goal/jak-project](https://github.com/open-goal/jak-project), ISC, very active. [V]

- It is a decompiler, compiler and native runtime for **GOAL**, Naughty Dog's own language. It works well because GOAL leaves recognisable structure in the binary. [V/C]
- **It does not transfer to ordinary C/C++ PS2 games.**
- The README says Jak 1 is complete and Jak 2 is in beta. [C] Press reported a Jak 3 beta around April 2026. [P]
- **Reusable:** ideas, especially its per-effect renderers, asset extraction and its treatment of VU code ([`game/mips2c`](https://github.com/open-goal/jak-project/tree/042158f89b86d971186c1dce94d6b03ef32ee180/game/mips2c)).
- **Contribution limit:** its [AI policy](https://github.com/open-goal/jak-project/blob/042158f89b86d971186c1dce94d6b03ef32ee180/AI_POLICY.md) requires disclosure and restricts AI-written contributions. Do not send generated patches there.

## 4. Reference emulators

| Project | Licence | Use |
|---|---|---|
| [PCSX2](https://github.com/PCSX2/pcsx2) | GPL-3.0+ | Reference for behaviour. [PINE](https://github.com/PCSX2/pcsx2/blob/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/PINE.cpp) allows memory access and save states over a socket; `pcsx2-gsrunner` replays graphics dumps. No GDB server was found. [V] Needs a user-supplied BIOS. |
| [Watson](https://github.com/JeanxPereira/Watson) | GPL-3.0 | Instrumented PCSX2: register, memory, graphics and sound traces; Windows. [C] |
| [Play!](https://github.com/jpd002/Play-) | BSD-style | Permissive second opinion |
| [iris](https://github.com/allkern/iris) | MIT | Readable permissive reference; slow; clone's last commit is April 2026 |

Run GPL tools as **separate programs**. Do not link or copy them into permissively licensed code.

## 5. Analysis tools

| Project | Licence | Assessment |
|---|---|---|
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | Apache-2.0 | Primary interactive analysis tool |
| [ghidra-emotionengine-reloaded](https://github.com/chaoticgd/ghidra-emotionengine-reloaded) | Apache-2.0 | **Required** for PS2: MMI, VU0 macro mode, symbol import, PCSX2 state import [V] |
| [ccc](https://github.com/chaoticgd/ccc) | MIT | Extracts `.mdebug` symbols and types |
| [rabbitizer](https://github.com/Decompollaborate/rabbitizer) | MIT | R5900 disassembler with Rust bindings; independent decoder check |
| [objdiff](https://github.com/encounter/objdiff) | Apache-2.0/MIT | Rust object comparison; supports PS2 |
| [decomp-compat-kit](https://github.com/JessiGodsibb/decomp-compat-kit) | MIT | Compiler identification, function finding for stripped files, SDK naming, per-function matching [C] |

**decomp-compat-kit is the closest neighbour to our proposed gap.** It proves that C *compiles to the same bytes*. Our gap is proving that rewritten native code *behaves the same*, which also covers Rust and deliberately changed code.

## 6. LLVM and Remill

- **[LLVM](https://github.com/llvm/llvm-project)** (Apache-2.0 with exception). R5900 support was [merged in January 2026](https://github.com/llvm/llvm-project/pull/176666), with soft float only; MMI, the PS2 FPU and VU0 are left for future work. **Use clang to compile generated C.** Do not rely on LLVM to understand PS2 binaries.
- **[Remill](https://github.com/lifting-bits/remill)** (Apache-2.0). Supports x86, ARM, PowerPC and SPARC; we found no MIPS or R5900 support. [V] Using it would mean writing the whole R5900 definition, including non-standard floating point. **Do not use.**

## 7. Matching decompilations

| Project | Licence | State |
|---|---|---|
| [ICO](https://github.com/nathanialf/ico) | MIT, with a notice excluding game IP | 100% of main and VU code, seven builds [C, progress badges]. Port: [ico-pc](https://github.com/nathanialf/ico-pc), MIT |
| [Eternal Ring](https://github.com/verdite-project/eternal-ring-decomp) | MIT | 97.75% of code bytes, 3,597 of 3,609 functions [C] |
| [Ratchet & Clank](https://github.com/OpenRAC/rac1-decomp) | GPL-3.0 | All functions of the PAL v2.00 build [C]. Port: [OpenRAC](https://github.com/OpenRAC/OpenRAC) |
| [Resident Evil Code: Veronica X](https://github.com/AshfordFamily/recvx-decomp) | MIT | Reported complete; needs Sony SDK files [C] |
| [Sly Cooper](https://github.com/TheOnlyZac/sly1) | CC0 | In progress |

## 8. Hardware-verified tests

[ps2autotests](https://github.com/unknownbrackets/ps2autotests) (ISC) has 55 prebuilt PS2 programs and 78 expected-output files. [V: counted] The outputs were recorded on real consoles. [C] They contain no commercial game data, which makes them the best foundation for our first proof of concept.

## 9. Runtime and multiplayer components

[wgpu](https://github.com/gfx-rs/wgpu) (Apache-2.0/MIT) for graphics, [SDL3](https://github.com/libsdl-org/SDL) (Zlib) for input and windows, [ggrs](https://github.com/gschup/ggrs) (MIT/Apache-2.0) for rollback, and [steamworks-rs](https://github.com/Noxime/steamworks-rs) (MIT/Apache-2.0) for Steam. [N64Recomp](https://github.com/N64Recomp/N64Recomp) (MIT) is the design ancestor of this recompiler family.
