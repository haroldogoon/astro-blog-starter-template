# PS2 technical analysis

What a native port must replace, and how hard each part is. Labels are defined in the [feasibility study](feasibility-study.md). Rows without a link are **[B]** background knowledge.

## 1. Machine map

| Unit | Job | What a port does | Difficulty |
|---|---|---|---|
| **EE core** (R5900) | Main CPU: 64-bit MIPS with 128-bit registers and Sony extensions | Translate to native code | Medium; largely solved |
| **EE FPU** (COP1) | Floating point that is not IEEE | Emulate its rules in generated code | Medium; subtle |
| **VU0** | Vector unit, used as CPU instructions or on its own | Translate; support both modes | Medium to high |
| **VU1** | Vector unit running small geometry programs | Translate programs, or replace them per effect | High |
| **DMAC, VIF, GIF** | Move and unpack data between units | Model at the packet level | High |
| **GS** | Rasteriser with 4 MB of local memory | Emulate on the GPU, or replace per game | **Very high** |
| **IOP** (R3000A) | Separate CPU for disc, pads, cards and sound | Replace services, or run its modules | High |
| **SPU2** | 48-voice ADPCM audio | Emulate the mixer | Medium |
| **IPU** | MPEG-2 decoding | Emulate, or decode videos directly | Low to medium |
| **EE kernel** | Threads, semaphores, interrupts | Replace at system-call level | Medium |

PCSX2's source is the most complete public description of these units: [CPU](https://github.com/PCSX2/pcsx2/blob/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/R5900OpcodeImpl.cpp), [FPU](https://github.com/PCSX2/pcsx2/blob/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/FPU.cpp), [VU](https://github.com/PCSX2/pcsx2/blob/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/VUops.cpp), [DMA](https://github.com/PCSX2/pcsx2/blob/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/Dmac.cpp), [GS](https://github.com/PCSX2/pcsx2/tree/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/GS), [SPU2](https://github.com/PCSX2/pcsx2/tree/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/SPU2), [IPU](https://github.com/PCSX2/pcsx2/tree/a06903e805d0e83612fc38d035aeb565ff3cd3e3/pcsx2/IPU). It is GPL: use it to understand behaviour, not as code to copy.

## 2. Executable and disc

- `SYSTEM.CNF` on the disc names the main ELF file. The ELF is little-endian MIPS with flags such as `0x20924001`. [V]
- Retail files are usually stripped. Some games left symbols or `.mdebug` data behind.
- **Overlays:** many games load code after start-up into addresses that other code used earlier. An address alone does not identify a function. **Every record must use executable hash + overlay + address.**
- Self-modifying code and code generated in memory cannot be translated fully ahead of time. Tools need detection and a declared fallback.

## 3. Translating the CPU correctly

| Issue | Consequence |
|---|---|
| Delay slots | The instruction after a branch runs before the jump; "likely" branches skip it when not taken |
| 128-bit registers | Every general register needs its upper half preserved |
| MMI instructions | Sony-specific SIMD that standard MIPS tools do not decode |
| Two multiply pipelines | Separate HI/LO and HI1/LO1 results |
| Non-IEEE floating point | No infinity or NaN, tiny values become zero, results round toward zero. Ordinary PC maths gives slightly different answers |
| Indirect jumps | Switch tables and function pointers need analysis plus a runtime lookup |
| Memory aliases | Cached, uncached and scratchpad views must map correctly |

The hardware-recorded tests in [ps2autotests](https://github.com/unknownbrackets/ps2autotests/tree/97469ffbed8631277b94e28d01dabd702aa97ef3/tests/cpu) cover integer, FPU, SIMD and VU0 macro behaviour, so this layer can be tested objectively. [V: coverage; not run]

**Consequence for rewritten code.** Clean Rust or C using normal `f32` can disagree with the original in edge cases. Each replacement must declare whether it promises **exact** results or results **within a tolerance**. Netplay and replays require exact.

## 4. Graphics: the largest risk

The usual path is EE → DMA → VIF1 → VU1 → GIF → GS. Games exploit it directly: they render into textures, reinterpret memory in different pixel formats and feed frames back for blur, shadows and glow.

| Strategy | Advantage | Cost |
|---|---|---|
| **A. Low-level:** reproduce GS memory and drawing on the GPU | Works across games | Accuracy and speed are hard; limited visual improvements |
| **B. Library-level:** replace Sony graphics library calls | Simpler and faster | Fails when a game bypasses the library, which is common |
| **C. Game-level:** identify each effect and write a native renderer | Best image quality and maintainability | Large manual effort per game |

**Recommendation: begin with A, then replace effects one at a time with C.** This is why the function-level workflow matters. OpenGOAL demonstrates C ([renderers](https://github.com/open-goal/jak-project/tree/042158f89b86d971186c1dce94d6b03ef32ee180/game/graphics/opengl_renderer)). BozoEngine demonstrates B, with its [coverage list](https://github.com/TheBozos/BozoEngine/blob/ad155bf4e0c246e447ad8b756891db09fdbb8939/docs/coverage.md). [V]

VU1 programs are uploaded while the game runs. A tool must capture each program, hash it and translate it. Eternal Ring's executable contains four and ICO's contains five. [V/C]

## 5. IOP and sound

| Strategy | Used by | Trade-off |
|---|---|---|
| Replace the services the game calls | BozoEngine; eternal-ring-recomp for disc, pads and memory card | Fast; needs work for each custom sound driver |
| Interpret the original modules from the user's disc | ps2-web-recomp; eternal-ring-recomp for sound | More general; the IOP also needs a kernel and timing |

Custom sound drivers are the most likely reason a second game fails after its CPU code works. [I]

## 6. Timing

Correct code can still hang if it expects an interrupt, DMA completion or vertical blank at a certain time. Use deterministic virtual time driven by frames and events. That also makes tests repeatable and lockstep multiplayer possible.

## 7. What can be automated

| Step | Automation |
|---|---|
| Read disc, identify and hash files | Full |
| Decode and translate EE instructions | Nearly full |
| Find functions in stripped code | High, with corrections |
| Resolve overlays and indirect jumps | Partial; tracing helps |
| Recognise SDK functions | High for known SDK versions |
| Recover names, types and intent | Low; human or AI drafts need tests |
| Generic low-level graphics | Partial |
| Widescreen, high frame rate, new lighting | Manual per game |

This table is our assessment **[I]**, informed by the projects reviewed.
