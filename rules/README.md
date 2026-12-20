# Compiler rules

A collection of tells in Dreamcast games' code about how it was compiled. It has no versions; the rules are simply the
current state of what is known. Time and volume will tell whether it is even possible to identify a compiler's version by its
tells. The current set applies to the listed games:

| Game | Decomp | State |
|---|---|---|
| Jet Set Radio (Europe) | [reshaped/jet-set-radio](https://github.com/reshaped/jet-set-radio) | every rule checked against its build, file by file |
| Crazy Taxi | [consolesplayingconsoles/crazy-taxi-decomp](https://github.com/consolesplayingconsoles/crazy-taxi-decomp) | the `nop` rule checked against its notes |
| Sonic Adventure (Europe and Japan) | [reshaped/sonic-adventure](https://github.com/reshaped/sonic-adventure) | every rule checked against its build, file by file |
| Power Stone | [FrescoFlacko/power-stone](https://github.com/FrescoFlacko/power-stone) | every rule checked against its build, file by file |
| Power Stone 2 | [FrescoFlacko/power-stone-2](https://github.com/FrescoFlacko/power-stone-2) | every rule checked against its build, file by file |
| SoulCalibur | [FrescoFlacko/soulcalibur](https://github.com/FrescoFlacko/soulcalibur) | every rule checked against its build, file by file |
| Shenmue I | [LemonHaze420/shenmue](https://github.com/LemonHaze420/shenmue) | every rule checked against its build, file by file |
| San Francisco Rush 2049 | [cabi24/SFRush2049-Dreamcast-decomp](https://github.com/cabi24/SFRush2049-Dreamcast-decomp) | every rule checked against its build, file by file |

Next:

- Sonic Adventure 2 ([reshaped/sonic-adventure-2](https://github.com/reshaped/sonic-adventure-2))
- Tokyo Bus Guide ([lhsazevedo/tbg-decomp](https://github.com/lhsazevedo/tbg-decomp))

## What a rule is

What a game's own code says about how it was compiled: a rule looks for something in the code and, where it finds it, says a
compiler release or an option. Each rule was learned from a decomp that found it, and is named in its `from` line.

One rule is one file. The folder says what the rule decides:

| folder | what its rules decide |
|---|---|
| [family/](family/) | which compiler family built the code |
| [flags/](flags/) | a compiler option |
| [releases/](releases/) | a compiler release, or the few it can be |

A rule that names several releases gives candidates: the code cannot tell them apart. A rule that names only a compiler (`shc`) says
the family and no release.

A rule that is only true of one compiler's code names the rule that finds that code, in a `needs` line, and decides only inside it.

A rule that decides `over file` counts what it finds in one original source file at a time, and names the stretch from the first
function that shows it to the last: the code of that file before and after is left to the rules that find something there.

## Running them

The rules are read by `compiler_rules.py` of [dc-decomp-kickoff](https://github.com/consolesplayingconsoles/dc-decomp-kickoff)
(`scripts/tools/1-2-baseline/`, `tools/1-2-baseline/` in a decomp), which also says how a rule is written. In a decomp:

```
python3 tools/1-2-baseline/compiler_rules.py <this folder>
```

It prints each stretch of code where a rule decides, with what was counted there. Nothing is compiled.

## Adding one

A rule comes from a decomp that already worked it out: say which in `from`. Write it in the folder for what it decides, named
for what it looks for.

Above the rule's own lines, comments say what it looks for and then, for each game it was seen or checked in, the same five lines:

```
# game      the game, with its region
# decomp    the decomp it comes from, as owner/repository
# seen in   which part of the game shows it
# compiler  the compiler and release that part was built with
# checked   what was counted, or that it was not
```

The engine reads none of this. It is there for whoever reads the rule next.
