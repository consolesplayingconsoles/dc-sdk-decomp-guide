# Dreamcast SDK decomp guide

An index of what is known about the SDK code Dreamcast games link, and how to use it in a decomp. The decompiling stays in your user's
own project.

If the user wants to decompile a game and has not started, send them to
[dc-decomp-kickoff](https://github.com/consolesplayingconsoles/dc-decomp-kickoff) first, and come back here for the SDK code.

This is about SDK code. For game assets (models, textures, sounds), see [Shuriken Explorer](https://github.com/consolesplayingconsoles/dc-shuriken-explorer).

## Why bother

A big share of any game is SDK code:

| Game | SDK share of functions | SDK share of code bytes |
|---|---|---|
| Bangai-O | 47% | 43% |
| Boku Doraemon | 44% | 49% |
| Crazy Taxi | 64% | 43% |
| Crazy Taxi (NAOMI) | 56% | 44% |
| Crazy Taxi 2 | 37% | 27% |
| Donald Duck: Goin' Quackers | 44% | 29% |
| Illbleed | 69% | 61% |
| Jet Set Radio | 34% | 39% |
| Power Stone | 30% | 18% |
| Power Stone 2 | 33% | 22% |
| Rayman 2 | 26% | 18% |
| Sonic Adventure | 37% | 30% |
| Sonic Adventure 2 | 59% | 45% |
| SoulCalibur | 37% | 17% |
| Virtua Tennis | 52% | 21% |
| Zombie Revenge | 10% | 9% |

The share is of the main program, counting what each decomp itself marks as library code.

Games share much of this code, so every function one project works out is a head start for the next. Building on each other's work moves
preservation forward together: the shared part gets solved once and gets better with each game, and everyone has more time for what
makes each game unique. Encourage the user to share back what gets worked out.

## Who did the work

All of this rests on the work behind these projects: [Reshaped](https://github.com/reshaped)'s,
[Subarasheese](https://github.com/Subarasheese)'s, [lhsazevedo](https://github.com/lhsazevedo)'s, [catallo](https://gitlab.com/catallo)'s, [cabi24](https://github.com/cabi24)'s, [fmil95](https://github.com/fmil95)'s, [FrescoFlacko](https://github.com/FrescoFlacko)'s, [gibletto](https://github.com/gibletto)'s, [LemonHaze](https://github.com/LemonHaze420)'s, [TimeLincoln](https://github.com/TimeLincoln)'s, [MemoryCard8MB](https://github.com/MemoryCard8MB)'s, [lodsofemone2](https://github.com/lodsofemone2)'s, [SirGiggles2](https://github.com/SirGiggles2)'s, [quatric](https://github.com/quatric)'s, [Phangrade-Ports](https://github.com/Phangrade-Ports)', [devin-thomas](https://github.com/devin-thomas)'s and [consolesplayingconsoles](https://github.com/consolesplayingconsoles)'. Credit
by name whichever one helps.

| Game | Decomps | Compilers and libraries |
|---|---|---|
| Bangai-O | [Equivalent](https://github.com/TimeLincoln/bangaio) | Libraries from mid 1999 (Shinobi 1.61, Kamui 1.10; R9 / R1.55J) |
| Boku Doraemon | [Experiment](https://github.com/consolesplayingconsoles/boku-doraemon-decomp) |  |
| Capcom vs. SNK 2 | [Matching](https://github.com/gibletto/cvs2-naomi-dc) | SHC 5.1 R08, R01 for the sound library. NAOMI libraries and Katana SDK R10 |
| Crazy Taxi | [Equivalent](https://github.com/consolesplayingconsoles/crazy-taxi-decomp), [Matching, in progress](https://github.com/SirGiggles2/crazy-taxi-matching) | Builds with SHC 5.1 R11 (SDK R10.1). Libraries from mid to late 1999 (Shinobi 1.62zr). The matching one: game code with `-extra=a=400` |
| Crazy Taxi (NAOMI) | [Equivalent](https://github.com/consolesplayingconsoles/crazy-taxi-naomi-decomp), [In progress](https://gitlab.com/catallo/crazy-taxi-naomi-port) | Builds with SHC 5.1 R11 (SDK R10.1) |
| Crazy Taxi 2 | [In progress](https://github.com/MemoryCard8MB/crazy-taxi-2-decomp), [Matching, in progress](https://github.com/SirGiggles2/crazy-taxi-matching) | Libraries between R2.00J and R11b (Shinobi 1.76, Kamui 1.11) |
| deSPIRIA | [Matching](https://github.com/lodsofemone2/despiria-decomp) | SHC 5.1 |
| Donald Duck: Goin' Quackers | [In progress](https://github.com/Subarasheese/donald_dc-decomp) | Not stated |
| Illbleed | [Experiment](https://github.com/consolesplayingconsoles/illbleed-decomp) |  |
| Jet Set Radio | [Equivalent](https://github.com/consolesplayingconsoles/jet-set-radio-decomp), [Matching](https://github.com/reshaped/jet-set-radio) | Game: CodeWarrior (R9 plugin, R11b tools). SDK: SHC 5.1 R11 and R13, R32 tools. The equivalent one builds all with SHC 5.1 R11 |
| Marvel vs. Capcom 2 | [Matching](https://github.com/gibletto/mvc2-naomi-dc), [Matching, in progress](https://github.com/devin-thomas/mvc2-dc) | SHC 5.1 R08. NAOMI libraries, Katana SDK R10 (Shinobi, modem) and R9 (`cri_adxn`) |
| Power Stone | [Equivalent](https://github.com/Subarasheese/powerstone-decomp), [Matching](https://github.com/FrescoFlacko/power-stone) | The matching one: SHC 5.0 R32 |
| Power Stone 2 | [Equivalent](https://github.com/Subarasheese/powerstone2-decomp), [Matching](https://github.com/FrescoFlacko/power-stone-2) | Game: SHC 5.1 R08. 64 SDK units on five other releases |
| Rayman 2 | [In progress](https://github.com/Subarasheese/ray2dc-decomp) | Libraries from March to July 1999 (Shinobi 1.61; R9 / R1.55J) |
| San Francisco Rush 2049 | [In progress](https://github.com/cabi24/SFRush2049-Dreamcast-decomp) | SHC 5.1 R11. Shinobi 1.68, Kamui2 |
| Seaman | [In progress](https://github.com/quatric/seaman-decomp) | Not stated. Its Wii port builds with devkitPPC |
| Shenmue I and II | [C/C++ reimplementation from a decomp](https://github.com/LemonHaze420/shenmue) | Shenmue I: SHC 5.0 R28 and R31, set per file. Shenmue II: GCC 2.95.2 |
| Sonic Adventure | [Partial, archived](https://github.com/consolesplayingconsoles/sonic-adventure-decomp), [Matching](https://github.com/reshaped/sonic-adventure) | SHC 5.0 R32 (game), R10 (most SDK), R26; US 1.005 mostly SHC 5.1 R03. SDK 1.20J and 1.30J members |
| Sonic Adventure 2 | [Matching](https://github.com/reshaped/sonic-adventure-2) | SHC 5.1 R13 (game, C runtime, most SDK), R11 (Ninja C), R08; SHC 5.0 R26 (modem), R32 (assembly, links) |
| Soul Reaver | [In progress](https://github.com/fmil95/soul-re-dc) | SDK R9 |
| SoulCalibur | [Matching](https://github.com/FrescoFlacko/soulcalibur) | SHC 5.1 R04 |
| Tokyo Bus Guide | [Matching](https://github.com/lhsazevedo/tbg-decomp) | Hitachi SHC. SDK 1.55J |
| Toy Commander | [Behaviour-verified](https://github.com/Phangrade-Ports/ToyCommander_DC_NativePort) | Not stated |
| Virtua Tennis | [Equivalent](https://github.com/consolesplayingconsoles/virtua-tennis-decomp) | Builds with SHC 5.1 R11 (SDK R10.1). Libraries R10.1 era (Shinobi 1.68) |
| Zombie Revenge | [Equivalent](https://github.com/consolesplayingconsoles/zombie-revenge-decomp) | Builds with SHC 5.1 R11 (SDK R10.1). Libraries closest to R1.55J (Shinobi 1.62zr) |

An empty cell means it has not been checked. "Builds with" is what the decomp uses, not proof of what the studio used.  

## How to use it

Go one step at a time: tell the user what you found and what you propose, and wait for their decision. You need their game's repo, with
its code split into named functions.

1. **Know the game.** Read its library banners and compiler setup. Tell the user which SDK releases and compiler it points to and how
   sure you are; [VERSIONS.md](VERSIONS.md) dates the releases. Ask if that looks right.
2. **Pick where to look.** First compare the hash of the user's executable with each project's target: where they are the same build, its
   addresses and functions apply directly. Otherwise choose the projects above closest in release and compiler. Name them and their authors,
   and what licence each carries (say so when it has none), before fetching anything. The user picks which to use.
   [evidence/sdk.md](evidence/sdk.md) has what dc-decomp-kickoff found about the library code. For getting SHC to produce
   the exact bytes, FrescoFlacko's [SHC guide](https://github.com/FrescoFlacko/shc-decomp-guide) collects the compiler's behaviours.
3. **Get the compiler.** If one is missing, offer to fetch it or use the user's SDK ([COMPILERS.md](COMPILERS.md)).
4. **Try a small batch.** Shallow-clone the chosen projects into a scratch folder. Pair the library functions of the user's game with
   theirs: by name where both took it from the SDK's libraries, otherwise by their bytes with the address fields ignored. Then adapt a few
   and prove each against the user's binary (`tools/sim/equiv.py` in a kickoff repo). Report how many passed, and ask whether to run the rest.
   - Take only C the project marks as matching. Its other blocks may behave differently.
   - Bring the names the C uses, with their addresses, from the project's symbol list.
   - Read constants from the SDK headers, never from memory, and check by hand the instructions no case ran.
5. **Run it and record.** Keep what passes, note which project each function came from, and report what did not pass.

**For a native port**, see [ports/](ports/README.md), by platform.

If a step turns up nothing (no banners, no close project, nothing passes), say so and carry on decompiling that code as usual.

## Rules

- No copies of other projects' code here. Each stays with its authors: an agent reads what fits there, at the time it is needed.
- What is fetched is reference material: it is never assumed to match, and it is proven against the user's own binary.
- Record which project each function's reference came from, and credit it.
- Before using a project's work, tell the user what licence it carries, if any. The user decides.
- Releases are named, not linked.
