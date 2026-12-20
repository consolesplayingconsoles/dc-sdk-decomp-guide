# Compilers

## Hitachi SHC

decomp.me's `compilers` release on GitHub (`decompme/compilers`) has these for Dreamcast:

- SHC 5.0: R10, R26, R28, R31, R32
- SHC 5.1: R01, R03, R04, R08, R11, R13

The R11 archive has no linker or `elf2bin`; the R13 archive has both.
When a decomp has no SDK, the agent fetches them with [`scripts/get_compilers.py`](scripts/get_compilers.py): it takes a
folder to put them in and, optionally, the decomp's folder, whose `.env` it then points there (`SDK_PATH`). The build's own
programs (R11, with R13's linker and `elf2bin`) go in `bin`. Each other release the decomp names, in a unit's header
(`@shc <release>`) or a range of `compiler_scan.txt`, goes in `shc-v<release>/bin`, and the `.env` gets `DC_SDK_ROOT`;
`--all` takes every release of the list above. Each download is checked against its SHA-256. The programs are Hitachi's and stay on the user's machine. If the download fails, ask the user for their own SDK R10.1.

## Metrowerks CodeWarrior

Not in that release: it comes from the user's SDK. Jet Set Radio's matching decomp builds with the R9 compiler plugin and the R11b
command-line tools.

## Which compiler each SDK release ships

| release | SH C compiler |
|---|---|
| 0.40 Release 4 | SH SERIES C Compiler Ver. 5.0 (Release 10), C++ 1.0 |
| Release 4 | Ver. 5.0 (Release 27) |
| 1.0B2, 1.00J | Ver. 5.0 (Release 28) |
| Release 8 (Europe) | SH SERIES C/C++ Compiler Ver. 5.1 (Release 03) |
| 1.42J | Ver. 5.1 (Release 04) |
| 1.55J, Release 9 | Ver. 5.1 (Release 08) |
| Release 10.1, Release 11b | Ver. 5.1 (Release 11) |
| 2.00J | Ver. 6.0 AD (Release 04) |
