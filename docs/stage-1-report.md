# Stage 1 report: recompiler comparison

Date: 2026-12-25. Linux only; **Windows is untested**. No game data was used.

**Recommendation: use ps2-web-recomp (MIT, C++) as the translation core, not the Eternal Ring Rust core.**
No permissive core meets the proof-of-concept target of 20 of 23 yet. The best score is 14.

## Results

All third-party code was built and run in a sandbox with no network, an empty environment, and no access to the home folder, repositories or tokens.
"Console tests" are the 23 CPU programs of ps2autotests whose output was recorded on a real PS2. A pass is an exact match of the whole output.
"Own check" is two generated programs (174 cases each, 87 operations) that none of the projects had seen.

| Project (commit) | Licence | Built | Project's own tests | Console tests | Own check |
|---|---|---|---|---|---|
| ps2-native-recomp (`b8bdb23`) | GPL-3.0+ | yes | none separate | **23/23** (55/55 of its full suite) | 2/2 |
| **ps2-web-recomp (`36006f7`)** | MIT | yes | 5/6 | **14/23** | 2/2 |
| relift (`8159e20`) | MIT | yes | 1/1 (PS2 part only) | 13/23 as shipped; 14/23 with one kernel gap bypassed | 2/2 |
| BozoEngine (`ad155bf`) | MIT | yes, invite codes off | 81/82 | 11/23 | 2/2 |
| Eternal Ring core (`591d81d`) | MIT | yes | 148/148 | 10/23 | 2/2 |
| PS2Recomp (`d21b8ac`) | GPL-3.0 | yes, studio and debug UI off | 550/550 | 7/23 | 0/2 (12 instructions wrong) |

## Why ps2-web-recomp

- **Integer, memory and most 128-bit code is right.** It passes all but one of the integer and memory programs, and 5 of 6 SIMD programs. In these runs it stops on untranslated code, so passes do not come from an interpreter.
- **Its nine misses are narrow:** floating-point rounding, NaN and signed-zero cases (3), FPU control registers (2), a branch inside a branch's delay slot (2), HI/LO results of two 128-bit multiplies (1), and VU0 microprogram state (1).
- **The design can reach full marks.** ps2-native-recomp started from this code and scores 23/23. Its fixes are GPL, so we must write our own from the console recordings and never copy them.
- **relift is the runner-up.** Its FPU arithmetic is the most exact of the MIT cores, but unaligned loads and stores (`lwl`, `ldl`, `swl`...) are wrong, and ordinary game code uses those. It also has no threads.

## Does the plan change?

**Yes, in one place.** The Eternal Ring core scored below the roadmap's limit of 15, so it is rejected as that document says.

- The translator becomes C++. Rust stays for our own tools: analysis, checking harness and function replacements. The trade-off is a mixed-language build and less Rust than planned.
- The proof of concept gains a first step: fix at least 6 of the 9 misses to reach 20/23. If that fails, the roadmap's "revisit the GPL decision" rule applies.
- ps2-native-recomp stays a separate reference program. Nothing else changes.

## Limits of these numbers

- Eternal Ring, BozoEngine, PS2Recomp and ps2-web-recomp could not print from these bare test programs. I added a small console hook to each scratch copy, and wrote the launcher for the first two. Some BozoEngine misses may come from my launcher.
- relift's extra pass (`ee/muldiv`) needed a patched test program. The same bypass exposed its unaligned-load fault; BozoEngine passes that same patched file.
- ps2-native-recomp targets this test suite explicitly, so its score overstates its lead. It also has an interpreter fallback, and I did not check whether it was used.
- Two project tests failed and were not investigated: `gt3_state` (ps2-web-recomp) and `profiler` (BozoEngine).
- These tests cover the CPU only, not graphics, sound or a real game.
