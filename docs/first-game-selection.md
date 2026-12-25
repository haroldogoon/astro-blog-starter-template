# First-game selection

Labels are defined in the [feasibility study](feasibility-study.md).

## 1. Recommendation

- **First: Eternal Ring (USA, `SLUS_200.15`)**
- **Second: ICO (PAL, `SCES_507.60`)**, on a different engine

The first game should be a **calibration target**, chosen so we can tell whether our tools are right. It should not be chosen because it lacks a port. If an unknown game fails, we cannot tell whether the decoder, runtime or our own replacement code is at fault.

**Trade-off:** both games already have native ports, so neither gives you a unique product. If a unique product matters more, choose a new title after both calibration games pass.

## 2. Why Eternal Ring

There are **two separate MIT-licensed projects for exactly the same executable**:

| | [eternal-ring-recomp](https://github.com/daveleone/eternal-ring-recomp) | [eternal-ring-decomp](https://github.com/verdite-project/eternal-ring-decomp) |
|---|---|---|
| Provides | A Rust recompiler and runtime | Matching C source |
| Status | Playable start to finish [C] | 97.75% of code bytes; 3,597 of 3,609 functions [C] |
| SHA-256 of executable | `fd878614…e4a6d` [V] | `fd878614…e4a6d` [V] |

The hashes are identical in the [recompiler config](https://github.com/daveleone/eternal-ring-recomp/blob/591d81dce114feefd97fc0c71cd14432b91e9ed5/config/slus_200.15.toml) and the [decompilation's ELF report](https://github.com/verdite-project/eternal-ring-decomp/blob/f97f2e2ff8676aac6a7e6b6990b267e1c0c9727e/docs/ELF_ANATOMY_REPORT.md). We can therefore compare translated code with reconstructed source, function by function, without first building either one.

It is also technically small: one main executable, about 984 KB of code, no EE overlays and four VU1 programs. [V: documented in the two projects]

**Weaknesses**
- The Rust runtime was built for this game, so success here says little about generality. ICO is the test for that.
- Both projects are young and depend on few people.
- It is an obscure launch title with limited audience appeal.
- You need the exact US disc. Other revisions will be refused.

## 3. Candidates compared

Scores are our judgement **[I]**: 5 is best. "Reference" means how well we can check our answers.

| Game | Reference | Technical simplicity | Licence fit | Reuse | Total /20 |
|---|---|---|---|---|---|
| **Eternal Ring** | 5 | 5 | 5 | 5 | **20** |
| **ICO** | 5 | 4 | 5 | 4 | **18** |
| Dynasty Warriors 2 | 3 | 3 | 4 | 3 | 13 |
| Ratchet & Clank | 5 | 2 | 2 | 3 | 12 |
| Sly Cooper | 2 | 3 | 4 | 2 | 11 |
| God of War II | 2 | 1 | 2 | 3 | 8 |
| Jak and Daxter | 5 | 1 | 1 | 1 | 8 |

| Game | Key facts | Why not first |
|---|---|---|
| **ICO** | [Decompilation](https://github.com/nathanialf/ico) reports 100% of main and VU code across seven builds; MIT. [Native port](https://github.com/nathanialf/ico-pc) exists. [C] | Our proposed Rust core has never run it; five VU1 programs and heavier image effects. Ideal second game |
| **Dynasty Warriors 2** | Shipped with symbols; used by [ps2kit](https://github.com/vs-sr-dev/ps2kit). [C] | No complete source to check against |
| **Ratchet & Clank** | [All functions matched](https://github.com/OpenRAC/rac1-decomp); [port exists](https://github.com/OpenRAC/OpenRAC). [C] | 19 level overlays and GPL source |
| **Sly Cooper** | [Decompilation in progress](https://github.com/TheOnlyZac/sly1); CC0. | Incomplete reference |
| **God of War II** | Claimed playable start to end by [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp). [C] | Pushes the hardware hard; strongest runtime is GPL |
| **Jak and Daxter** | [OpenGOAL](https://github.com/open-goal/jak-project) is excellent. | Written mostly in GOAL, so it would not test a general C/C++ workflow |

## 4. Why ICO second

- Different developer and engine, so it exposes assumptions built into the Eternal Ring runtime.
- Full source reference for diagnosing failures.
- A separate MIT [static recompilation](https://github.com/nathanialf/ico-recomp) gives a third comparison point.

**Falsifiable generality test:** if ICO cannot reach interactive gameplay without putting ICO-specific addresses in shared crates, the runtime is not general and the architecture must be revisited.

## 5. Rules for a later, original target

1. You own a disc and can dump it.
2. No active port or decompilation already serves it.
3. Few overlays, and preferably leftover symbols.
4. Existing local multiplayer, if online play is a goal.
5. A rights holder with no recent action against similar work. Bandai Namco and Take-Two titles are excluded for now; see the [risk register](risk-register.md).

## 6. What you would need

- Your own Eternal Ring US disc image for Stage B of the PoC. **Stage A needs no game.**
- Your own PAL ICO disc for the second-game milestone.
- A BIOS from your own console only if we use PCSX2 as a reference.
