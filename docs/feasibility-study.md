# RetroNative: feasibility study

Research snapshot: 2026-12-25. Research only; nothing has been implemented.

**Evidence labels used in all eight documents**

| Label | Meaning |
|---|---|
| **[V]** | Verified: read directly in the project's source, licence file, git history or API metadata at the pinned commit |
| **[C]** | Claimed: stated by the project's authors; not reproduced here |
| **[P]** | Press or web-search report; primary source not read |
| **[B]** | Background knowledge about the PS2; not re-verified for this study |
| **[I]** | Our inference or judgement |

**Nothing was executed.** No recompiler, emulator, Ghidra or REE/REA build was run. Every compatibility figure and "playable" statement about another project is therefore **[C]**, never a measured result.

## 1. Verdict

| Question | Answer |
|---|---|
| Can PS2 machine code be turned into native Windows code? | **Yes.** Several open-source static recompilers do it. [V: the code exists; C: the results] |
| Can a user-supplied ISO become a polished native game automatically? | **No, not in general.** One of the most automated projects lists about 100 games as tested, but only 35 worked without game-specific work and only four are recorded as played from start to end. [C] |
| Should RetroNative write its own recompiler? | **No.** At least six exist, two of them in Rust. |
| Should REE be the central layer? | **No.** It has no PS2 support and appears to reject PS2 executables (section 3). |
| Would one universal IR connect everything? | **No.** Share an evidence database and a small C ABI instead (section 4). |
| Is there something worth building? | **Yes, but narrower than the original vision:** a workbench that moves a game function by function from recompiled code to verified, readable source. |

**Overall: feasible if the scope is changed.** The premise that the main missing piece is a PS2-to-native translator was reasonable in mid-2026. It is out of date now.

## 2. Five things that must not be confused

| Approach | What it does | What you get | Example |
|---|---|---|---|
| Emulator | Imitates the console while the original program runs | Compatibility, no source | PCSX2 |
| Decompiler | Suggests readable code from machine code | A draft for a person to correct | Ghidra |
| Static recompiler | Translates machine code to native code ahead of time | Fast native code that is still shaped like MIPS assembly | PS2Recomp |
| Matching decompilation | People write source that compiles to the original bytes | Proven, readable source; huge effort | ICO, Ratchet & Clank |
| Native port | Game code plus replacement graphics, audio, input and OS layers | A maintainable PC game | OpenGOAL, ico-pc |

A recompiled game still needs a **runtime** that replaces the PS2's graphics, sound, disc and OS. In every project measured, the runtime is far larger than the translator: about 14k lines of translator against 59k of runtime in PS2Recomp, and 5.8k against 32.7k in eternal-ring-recomp. [V] **The runtime is the main cost, not the translation.**

## 3. REE identity report

"REE" is ambiguous, so it is an **unconfirmed dependency** until you confirm it.

| Candidate | What it is | Fit with your description |
|---|---|---|
| [gryszzz/reverse-engineer-everything](https://github.com/gryszzz/reverse-engineer-everything) | TypeScript, MIT, about 46 stars, v6.4.0. Brands itself "REE". A web UI and CLI layered on REA. [V] | **Best match by name** |
| [morluto/rea](https://github.com/morluto/rea) | "Reverse Engineer Anything". TypeScript, MIT, about 510k stars, v7.1.0. The engine beneath the project above. [V] | **Possibly the one you meant** if you remember a very popular project |
| [mrsandipmandal/reverse-engineer-everything](https://github.com/mrsandipmandal/reverse-engineer-everything) | Go, Apache-2.0, about 4 stars, pre-alpha. File inventory only; no disassembly. [V] | Same repository name, much weaker match |

**Verified capabilities of REE/REA [V].** They drive external tools (Ghidra, Hopper, IDA and others) for AI agents through a CLI and MCP server, store evidence records, and track what remains to be reconstructed. They are **not** a decompiler, emulator or recompiler.

**PS2 blocker, found by reading code and not by running it.** Real PS2 executables carry ELF flags `0x20924001` (R5900 machine type). [V: `readelf` on `alu.elf` from ps2autotests; the Eternal Ring decompilation documents the same value] Both projects reject MIPS files with a machine-specific type: see [REA `GhidraMipsProfile.ts`](https://github.com/morluto/rea/blob/e9e46f83cb971a8713fffee83f302c9969ca363c/src/ghidra/GhidraMipsProfile.ts) and [REE `GhidraMipsProfile.ts`](https://github.com/gryszzz/reverse-engineer-everything/blob/3e8f7df4e6d5064d812685e704b4853da1608da3/src/ghidra/GhidraMipsProfile.ts). [V]

**The fix looks bounded.** REA already handles Sony's PSP CPU using a user-installed Ghidra extension ([PSP provider guide](https://github.com/morluto/rea/blob/e9e46f83cb971a8713fffee83f302c9969ca363c/docs/providers/ghidra-psp.md)). An R5900 profile could follow the same pattern. [I]

**Decision: REE/REA is optional.** Use it later as an AI-facing front end, behind an adapter, and prefer upstream REA. Do not make it the core, because it lacks PS2 analysis, dynamic tracing, recompilation, asset handling and build tracking.

## 4. IR decision

**Decision: no universal IR.**

- The five main PS2 recompilers examined (PS2Recomp, ps2-web-recomp, ps2-native-recomp, BozoEngine, ps2kit) translate instructions directly to C or C++. None has an IR. [V: source inspection]
- Existing IRs serve different purposes: Ghidra P-code supports decompilation, OpenGOAL's IR2 represents one compiler's output, and [relift](https://github.com/USA-RedDragon/relift)'s IR supports lifting and optimisation. [V] Converting between them loses information and adds a second place for bugs. [I]
- What the tools really need to exchange is **facts**: function boundaries, names, types, overlays, hashes, test results and where each fact came from.

| Share this | Purpose |
|---|---|
| Evidence database (SQLite plus JSON export) | Connects analysis tools, recompilers and test results |
| A small C ABI (CPU context plus runtime calls) | Lets recompiled C, hand-written Rust/C and the runtime call each other |

The trade-off is that we give up cross-tool optimisation passes, which we do not need because clang already optimises the generated C. If an IR becomes necessary, for example to cross-check one translator with another, reuse relift's.

## 5. What is missing today

We found no general tool covering the items below. This is a search result, not proof that none exists.

1. **A reusable function-level bridge** from recompiled code to maintainable source: use the recompiled function as the reference, replace it with hand-written code, compare on many inputs, and switch between versions. Per-game versions exist in [celosia](https://github.com/HenryKun55/celosia) ("check builds") and [ps2kit](https://github.com/vs-sr-dev/ps2kit) (`difftest.py`). [V] That shows the method is workable; it has not been packaged for general use.
2. **A shared, versioned fact store.** Each tool uses its own TOML, CSV, YAML or Ghidra project.
3. **A neutral comparison of recompilers** on the same hardware-verified tests.
4. **A game-independent Rust runtime.** The best Rust candidate contains addresses specific to one game. [V]

## 6. Can users expect graphics, controls, performance and multiplayer?

| Goal | Feasibility | Condition |
|---|---|---|
| Higher resolution, widescreen | Good | Often needs per-game HUD and culling fixes |
| Modern controllers, keyboard/mouse | Good for pads | Mouse camera needs per-game code |
| Above-original frame rate | Per game | Physics and logic are often tied to the frame rate |
| New lighting, high-quality assets | Per game, large effort | Needs understanding of the renderer, not just translation |
| Online play for games with local multiplayer | Plausible | Lockstep needs identical, deterministic builds. [BozoEngine documents this](https://github.com/TheBozos/BozoEngine/blob/ad155bf4e0c246e447ad8b756891db09fdbb8939/docs/netplay.md) for 2 to 4 players [C] |
| Multiplayer in single-player games | New game development | Out of scope for the toolchain |

## 7. Open questions for you

1. **Which project is REE:** `gryszzz/reverse-engineer-everything` or `morluto/rea`?
2. **Licence:** permissive (recommended), or GPL? GPL would let us link the most compatible runtimes, but every linked part of the project would have to be GPL.
3. **Which PS2 discs do you own** and can you dump? The game-specific stages depend on it.
4. **Is the goal a toolchain or one finished game?** The recommendation assumes a toolchain, proven on known games.
5. **Where should this live?** This repository is an unrelated Astro blog. A dedicated repository is recommended, private at first.
6. **May we build and run third-party recompilers** for the comparison? An attempt to run two projects' builds was blocked by the session's permission checks and was not retried.
7. **Will you take legal advice** before anything game-specific is published?

## 8. Limits of this study

- Sites not reachable from this environment: opengoal.dev, recompsoftware.com, heldgames.com, recompendium.com, decompbuddy.com, infoq.com. Nothing here relies on them as primary evidence.
- Star counts, activity and commits are a one-day snapshot of a very fast-moving field.
- This is not legal advice.

**Related:** [prior art](prior-art-review.md) · [integration matrix](integration-matrix.md) · [PS2 analysis](ps2-technical-analysis.md) · [first game](first-game-selection.md) · [architecture](revised-architecture.md) · [roadmap and PoC](development-roadmap.md) · [risks](risk-register.md)
