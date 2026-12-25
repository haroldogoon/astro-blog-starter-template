# Revised architecture

Status: **proposal awaiting approval.** Labels are defined in the [feasibility study](feasibility-study.md).

## 1. Change of direction

| Original idea | Revised |
|---|---|
| Build an ISO-to-Windows converter | Build a **workbench** around converters that already exist |
| REE at the centre | A small Rust core at the centre; REE/REA optional |
| Universal IR | Shared evidence database plus a small C ABI |
| Everything in Rust | Rust for our code; generated C for bulk translation; existing tools in their own languages |
| Automatic conversion | Automatic baseline, then verified replacement one function at a time |

## 2. Overview

```text
 User's disc (stays local)
        |
        v
 [Import] hash, ELF, overlays, assets
        |
        v
 +--------------------- Evidence database ----------------------+
 | binaries, functions, symbols, types, tests, provenance       |
 +---^--------------^------------------^------------------^-----+
     |              |                  |                  |
 [Ghidra + EE]  [Recompiler]     [Test harness]     [Reference]
  names, types   EE -> C          compares versions   PCSX2 in a
                 VU1 -> Rust      of a function       separate process
                    |                  ^
                    v                  |
                 clang           [Rust/C replacement]
                    |                  |
                    +------ C ABI -----+
                               |
                               v
                     [Runtime] graphics, audio,
                     input, files, kernel services
                               |
                               v
                     Local native Windows build
```

## 3. Components

| Component | New or reused | Responsibility |
|---|---|---|
| `workbench` CLI | **New**, Rust | Runs import, analyse, translate, build, test, report |
| Evidence database | **New**, SQLite with JSON export | Facts and their sources |
| Tool adapters | **New**, thin | Ghidra, rabbitizer, ccc, recompilers, PCSX2 |
| Function test harness | **New**, Rust; borrows from ps2kit | Compares two implementations of a function |
| Decoder, loader, translator | Reused and extended | eternal-ring-recomp crates, if they pass M1 |
| Runtime | Reused; split into shared and game parts | GS, VU1, audio, input, kernel |
| Game pack | **New per game** | Config, hooks, replacements, enhancements |
| Agent interface | Optional | REA, or a small MCP server over the database |

## 4. Evidence database

A function is identified by **executable SHA-256 + overlay ID + address + size**, never by address alone.

Each fact stores its value, source tool and version, confidence, and review state. Conflicts are kept rather than overwritten. For example, two tools that disagree about where a function ends create a visible conflict.

| State | Meaning |
|---|---|
| `discovered` | A tool reports that the function exists |
| `translated` | Native code was generated with no unsupported instructions |
| `drafted` | A person or AI wrote a replacement |
| `verified` | The replacement passed the declared comparison |
| `accepted` | A person reviewed it |

AI output begins as `drafted` and cannot become `verified` without a test.

## 5. The C ABI

Start from eternal-ring-recomp's design: one CPU context struct with checked offsets and 16 runtime calls for memory, system calls, hooks and indirect calls. [V]

Each function can then run as:
1. **recompiled** (default and reference)
2. **replacement** (Rust or C)
3. **check** (run both from the same state, then compare)

**What check mode compares:** return values, registers the calling convention preserves, all memory written, and runtime calls in order. Functions that touch hardware or block need recorded calls. The harness must report anything it cannot isolate as **not verifiable**, not as a pass.

**Trade-off:** a CPU context is slower than normal function arguments. Clean replacements can call each other directly once both sides are verified.

## 6. Key decisions and trade-offs

| Decision | Gain | Cost | Reverse it if |
|---|---|---|---|
| Rust/MIT core from eternal-ring-recomp | Matches your Rust goal; permissive; small | One-game heritage, one author | It fails the M1 threshold |
| Generate C, not Rust | Faster builds, strong optimiser | Needs clang; unsafe boundary | Generated Rust becomes practical |
| Low-level graphics first | One path for many games | Slower and harder to enhance | A game fits library replacement clearly better |
| Permissive licence | Freedom to reuse and publish | Cannot link PCSX2 or the most compatible runtime | You choose GPL |
| No universal IR | Less work, fewer bugs | No cross-tool optimisation | Two real consumers need one |
| Pin upstream code and contribute back | Lower maintenance | Upstream may change or disappear | Upstream goes inactive; then maintain a fork |

**Fallback:** ps2-web-recomp (MIT, C++) has broader hardware coverage. The database, harness and game packs stay the same because they depend on the C ABI and adapters, not on a specific recompiler. An adapter for its different ABI would be needed.

## 7. Enhancements

- **Shared:** resolution, input mapping, audio output, saves, frame pacing.
- **Per game:** widescreen HUD, field of view, high frame rate, new lighting, asset replacement.
- **Rule:** the original-behaviour mode stays available, so regressions can be measured.

## 8. Multiplayer (optional, late)

Start with **input lockstep** for games that already have local multiplayer. It needs deterministic builds, but no knowledge of game internals. Add **rollback** with [ggrs](https://github.com/gschup/ggrs) only if save and restore are fast enough. Steam support is an optional transport. Adding multiplayer to a single-player game is a separate project.

## 9. Distribution boundary

| May be published | Must stay on the user's machine |
|---|---|
| Our tools, runtime and tests | Disc, BIOS and extracted assets |
| Synthetic and ps2autotests fixtures | Generated C and native game code |
| Game-independent documentation | The playable game build |

**Undecided:** game packs. Address lists and hooks look harmless but have been challenged; see the [risk register](risk-register.md). Keep them private until you have legal advice.

## 10. Proposed repository layout (not created)

```text
crates/workbench  crates/evidence  crates/harness  crates/adapters
third_party.toml  (pinned upstream versions and licences)
fixtures/         (synthetic only)
games/            (private packs, separate repository)
docs/
```
