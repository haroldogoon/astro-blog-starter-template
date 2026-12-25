# Risk register

Likelihood and impact are our judgement **[I]**: H, M or L. Labels are defined in the [feasibility study](feasibility-study.md). **This is not legal advice.**

## 1. Top five

1. Legal exposure from anything derived from a specific game (L1, L2)
2. Graphics and VU1 cost far more than CPU translation (T1)
3. The Rust core does not generalise beyond one game (A1)
4. The ecosystem moves faster than we do (A3)
5. Young upstream projects disappear or have unclear code origins (A2, L4)

## 2. Legal and licensing

| ID | Risk | L | I | Mitigation |
|---|---|---|---|---|
| L1 | Generated code or a game build is treated as a derivative work | H | H | Never distribute either; generate on the user's machine |
| L2 | Address lists, hooks or patch files are challenged even without assets | M | H | Keep game packs private and separate; get advice before publishing |
| L3 | Disc or BIOS copying breaches local anti-circumvention or copyright law | M | H | User supplies their own dumps; no decryption tools or download links; country-specific advice |
| L4 | MIT projects contain code copied or closely derived from GPL sources | M | H | Provenance audit before adoption; code-similarity scan; keep a replacement option |
| L5 | GPL code enters the permissive core | M | H | Separate processes; automated licence checks in CI |
| L6 | Decompilations include content their licence cannot grant | M | M | Treat them as local test references; do not copy their source into our repository |
| L7 | Trademarks imply endorsement | L | M | Neutral product name and clear disclaimer |

### Evidence from takedown notices

From [github/dmca](https://github.com/github/dmca), September to December 2026:

- **Bandai Namco** removed a PS2 *Ace Combat 04* project ([8 December](https://github.com/github/dmca/blob/e56f20e8d358f6c9043bedc3141c916279c9e7e0/2026/12/2026-12-08-ace-combat.md)). A separate [3 December notice](https://github.com/github/dmca/blob/e56f20e8d358f6c9043bedc3141c916279c9e7e0/2026/12/2026-12-03-bandai-namco-2.md) argues that address-listing config files, patch scripts and hooks infringe, not only assets. [V: the notice makes this argument]
- **Take-Two** rejected the "bring your own files" defence in a [22 December notice](https://github.com/github/dmca/blob/e56f20e8d358f6c9043bedc3141c916279c9e7e0/2026/12/2026-12-22-take-two.md). That case involves leaked builds, so its facts differ. [V]
- **We found no notice** in those months naming PS2Recomp, ps2-web-recomp, ps2-native-recomp, BozoEngine, OpenGOAL, ICO, OpenRAC, eternal-ring-recomp or PCSX2. [V: text search]

A notice is a claim by a rights holder, not a court ruling. The absence of a notice is not permission.

## 3. Technical

| ID | Risk | L | I | Mitigation |
|---|---|---|---|---|
| T1 | GS and VU1 behaviour is inaccurate or slow | H | H | Reuse an existing renderer; start with a simple game; compare images |
| T2 | FPU differences cause subtle gameplay changes | H | M | Console-recorded tests; exact or tolerance contract per function |
| T3 | Overlays or generated code are missed | M | H | Identity includes overlay; trace execution; fail visibly |
| T4 | Timing assumptions cause hangs | H | M | Deterministic virtual time; event traces |
| T5 | Custom IOP sound drivers do not work | H | M | Interpret the disc's own sound modules, as eternal-ring-recomp does; replace other services |
| T6 | Function tests miss hidden state and give false confidence | M | H | Track all writes; deliberate bugs; "not verifiable" result |
| T7 | High frame rates break game logic | H | M | Per game; keep original simulation rate and interpolate where possible |
| T8 | Netplay desynchronises | M | M | Same build only; state hash each frame |
| T9 | Windows toolchain differences | M | M | Windows CI from M1; standardise on clang |

## 4. Architecture and project

| ID | Risk | L | I | Mitigation |
|---|---|---|---|---|
| A1 | The Rust runtime is too tied to Eternal Ring | M | H | M1 threshold; M4 generality test; ps2-web-recomp fallback |
| A2 | Single-maintainer upstream stops | H | M | Pin versions; permissive licence allows a fork; keep adapters thin |
| A3 | Another project closes our gap first | M | M | Short milestones; re-survey at each stop point; contribute instead if so |
| A4 | Scope grows back to "convert any ISO" | H | H | Approval at stop points; explicit non-goals |
| A5 | REE identity is wrong | M | L | Optional dependency; confirm at M0 |
| A6 | AI-written code is plausible but wrong | H | H | Starts as `drafted`; tests and human review required |
| A7 | Upstream claims do not reproduce | M | H | Measure in M1 before adopting |
| A8 | Upstream rejects AI-assisted patches | M | L | Check each policy; OpenGOAL restricts them [V] |
| A9 | Third-party build scripts are unsafe | L | H | Pinned commits, isolated container, no secrets, your approval first |

## 5. Assumptions to disprove

| Assumption | Tested in |
|---|---|
| The Rust translator handles programs other than Eternal Ring | M1 |
| Enough functions can be isolated for automated comparison | M2 (PoC Stage B) |
| The runtime can be separated from its first game | M3 |
| The same shared runtime can run ICO | M4 |
| Process separation satisfies GPL obligations | Legal advice |
| Private game packs are acceptable | Legal advice |

## 6. Stop conditions

- A credible legal objection to the project or an adopted component
- Copied GPL code found in the chosen permissive core with no practical replacement
- The harness fails to detect deliberate bugs
- ICO requires game-specific code throughout the shared runtime
