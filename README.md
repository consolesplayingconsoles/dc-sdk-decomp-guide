# dc-sdk-decomp-guide

dc-sdk-decomp-guide is an **index of work on Dreamcast SDK code**, with a guide your AI agent follows to use it. It lists decomp projects
and their compilers, SDK releases by date and name, and ports by platform. The work stays with its authors.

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

What you get:

* **A guided walkthrough** your agent follows, asking you at each step ([`AGENTS.md`](AGENTS.md#how-to-use-it))
* **The projects to learn from**, with the compilers and libraries of each game ([table](AGENTS.md#who-did-the-work))
* **SDK releases** by date and exact name ([`VERSIONS.md`](VERSIONS.md))
* **Compilers**, and a script that fetches the ones a decomp needs ([`COMPILERS.md`](COMPILERS.md))
* **Compiler rules**: what a game's code says about how it was compiled ([`rules/`](rules/README.md))
* **What dc-decomp-kickoff found about the library code** ([`evidence/sdk.md`](evidence/sdk.md))
* **Ports** by platform, and where each came from ([`ports/`](ports/README.md))
* **Compiler behaviours**, in FrescoFlacko's [SHC guide](https://github.com/FrescoFlacko/shc-decomp-guide)

Decompiling a game from the start? Begin with [dc-decomp-kickoff](https://github.com/consolesplayingconsoles/dc-decomp-kickoff). For game
assets, see [Shuriken Explorer](https://github.com/consolesplayingconsoles/dc-shuriken-explorer).

## Install

Clone it beside your decomp:

```bash
git clone https://github.com/consolesplayingconsoles/dc-sdk-decomp-guide
```

Then tell your agent to follow its `AGENTS.md` on your game.

**What you provide:** your game's decomp, with its code split into named functions.

## Licence

[CC BY-NC-SA 4.0](LICENSE): use it, change it and share it, with credit, not for money, and share your changes under the same licence. It
covers this repository's own text, tables and script.

## Third-party sources

The projects named here belong to their authors, under their own terms. Code is read from them when it is needed, not copied into this
repository. We have no affiliation with the compiler archive or the SDK releases named, and make no representation regarding their
contents or licensing. Nothing is retrieved without your confirmation, and you are solely responsible for determining whether you are
entitled to obtain and use any such material.

## Acknowledgements

| Who | For |
|---|---|
| **decomp.me** | Keeps the compiler archive the script fetches from. |
| **reshaped** | Matching decompilations of Dreamcast games, the reference for how their libraries were built. |
| **cabi24** | Matching decompilation of San Francisco Rush 2049, in progress. |
| **catallo** | NAOMI Crazy Taxi decompilation and the MiSTer ports. |
| **fmil95** | Decompilation of Soul Reaver, with its SDK symbol lists. |
| **FrescoFlacko** | Matching decompilation of Power Stone 2. |
| **LemonHaze** | Decompilation of Shenmue I and II, with its Windows and Linux hosts. |
| **lhsazevedo** | Matching decompilation of Tokyo Bus Guide. |
| **Subarasheese** | Decompilations of Power Stone, Power Stone 2, Rayman 2 and Donald Duck: Goin' Quackers. |

## About the author

📸 **Instagram:** [@consolesplayingconsoles](https://www.instagram.com/consolesplayingconsoles/)

🔗 **Everything else:** [consolesplayingconsoles.com](https://consolesplayingconsoles.com)

☕ **buymeacoffee:** [@consolesplayingconsoles](https://buymeacoffee.com/consolesplayingconsoles)
