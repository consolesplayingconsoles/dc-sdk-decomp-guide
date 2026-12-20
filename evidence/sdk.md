# The SDK

What dc-decomp-kickoff found about the library code the games link, filed by step as a game is.

The steps are those of [dc-decomp-kickoff](https://github.com/consolesplayingconsoles/dc-decomp-kickoff). "The skill", and the tool,
test and backlog names below, are the kickoff's.

## Step 2: Signature-driven baseline

### SDK headers as types (R10.1 headers, also tried on the Boku project, 2026-10-08)
- Run: 2026-10-08. 174 headers; what Ghidra's C parser tripped on, all handled by `sdk_headers.py`:
  form feeds between declarations (every Kamui API header), `(Void)` / `(VOID)` / `(KMVOID)` as an
  empty parameter list (a typedef of void is "not permitted" as a parameter), Shift-JIS comment
  bytes, `KMAPI` / `IN` / `OUT` / `CRIAPI` attribute macros, a missing `machine.h`, and headers
  that use a type a later header defines (second parse pass). One header still fails and should:
  `sg_sm.h` declares `smVcntInitG(OvLib ovl)` with a type no R10.1 header defines (`OVLIB` exists,
  `OvLib` does not), a bug in the SDK itself
- Parsed: 2,372 function prototypes, 423 structs. Applied: Boku 216 of 1,157 named functions,
  Crazy Taxi 143 of 546; the rest are library internals (`mw*`, `kmi*`, `vmsfs_*`, `mpdrv_*`,
  `sd*` internals) that no public header declares. Pool words pointing at prototyped functions
  typed (Boku 795), every pool word pointing at a function marked constant (7,303)
- Effect: `pPVar2 = (*PTR_pdGetPeripheral)(0x12)` now carries `PDS_PERIPHERAL *`; the decompiler
  does not fold the constant pool pointer into a direct call, so the call keeps its pointer name

## Step 5: Incremental script-generated decomp

### Four library strip walkers that differed on registers spilled around a call (Jet Set Radio, 2026-12-03)
- FUN_8c24f7f8, FUN_8c255f14, FUN_8c2503b8 and FUN_8c256b00 (Kamui strip walkers, generated C, proven on hand strip cases) DIFFERED on
  their call to FUN_8c25755c or FUN_8c257a3c: the original compared on 11 stack words, the C on none.
- The original: `mov.l r1..r6,@-r15`, `fmov.s fr4,fr5,fr9,fr10,fr11,@-r15`, the call, then the same 11 popped back into the same
  registers. These are SHC keeping caller-saved registers live across the call, not arguments: the callee reads nothing above its
  entry SP on its 15 cases, and its code has no access past its 324-byte frame. The checker compared every word pushed since the last
  call (`equiv.pushed_words`), past the callee's prototype; the C keeps the values in callee-saved registers and pushes nothing.
- A first reading blamed the generator's stack arguments, then the prologue's saves (11 also); both wrong. (The path in FUN_8c256b00
  runs through a routine Jet Set Radio's functions.txt does not list: [Jet Set Radio evidence](https://github.com/consolesplayingconsoles/dc-decomp-kickoff/blob/main/docs/evidence/jet-set-radio.md), 2026-12-03.)
- Fixed: a word pushed for a call and popped back into the register it was pushed from after it, not stored over in between, is a
  spill (`sh4sim` `stackspill`, `Memory.popped`) and not counted as pushed. A word dropped with `add #n,r15`, popped into another
  register or stored over is compared as before (`tests/test_stack_spill`; `tests/test_stackwords_past_prototype` unchanged). With
  it, all four EQUIVALENT: FUN_8c2503b8 490 of 1267 instructions, FUN_8c256b00 492 of 1278, FUN_8c24f7f8 332 of 655, FUN_8c255f14
  334 of 665.
- On the way: `tests/test_mockscramble` failed on the new check of the registers handed back (`kept_changed`): its made-up
  original wrote r8 without saving it. The copy now goes through r1; the test asserts what it did.

### Two library strip streamers that store the caller's r9 (Jet Set Radio, 2026-12-03)
- FUN_8c24070c (776 bytes) and FUN_8c260efc (792 bytes), Kamui strip streamers, generated C on 40 hand strip cases each, DIFFERED on
  their first case: each vertex block stores r9 into the output (`mov.l r9,@r3` at 8C2407EE and 8C260FEE), and r9 is only set later,
  from FUN_8c27b774's result. On the first vertex the original writes whatever its caller left in r9; the C has an uninitialised local
  there, with a value of its own.
- Fixed in the checker: a case whose original changes with r8-r14 or fr12-fr15 it never set is run again with them filled as the unset
  frame words are (`equiv.saved_dependent`, `saved_mask`); the same path, and the values they reach are left out; a path that changes
  with them, and the case is set aside (`tests/test_equiv_unsetregs`).
- Then both failed on an alias variant (`output r7 over r4`: the checker's own input, the output pointer set onto the strip): the
  averaged position handed to FUN_8c279f68 was 0.6000 in the original and 0.6333 in the C. The r9 word, stored over the strip, was read
  back as a vertex index (0C80001A, the upper half of that word). The masks left out written bytes, call registers and stack words, not
  a call's buffer nor what the callee reads through it. Fixed: they do (`bufs`, `reach`). FUN_8c260efc EQUIVALENT: 82 cases, 386 of 388
  instructions (8c26111c-8c26111e not run), in `sdk/kamui/gen_qr.c`.
- FUN_8c24070c then differed on its closing vertex: 0.625 in the original, 2.125 in the C, at a float the r9 index had picked. The mask
  worked byte by byte, and all three reruns kept that float's top byte at 0x3F, so the byte stayed compared. Fixed: a store any byte of
  which changes is left out whole (`tests/test_equiv_unsetregs`). All 747 generator and checker tests pass with the three changes.
- Then alias case 81: the output over the strip's counts runs the original through 16,100 calls, and at call 281 the C passes the
  second and third vertices swapped. The C's own value in place of r9 (0x00034002), read back as strip data, changes which vertex comes
  next; none of the three fills changes the original's path, so no mask can stand for it. On the console the output is the store queue
  (the E0000000 and F0000000 tags, `pref` on the output), never over the strip: the variant checks an input the game cannot give.
- The mistake: three checker changes were proposed one after another to bring one function through. The first two serve any function
  whose caller's leftovers reach memory; the alias case was seen on this function alone, and was closed by hand instead: `t8 = 0` (the
  C's stand-in for r9) before the first store. EQUIVALENT: 82 cases, 378 of 380 instructions (8c24091c-8c24091e not run), in
  `sdk/kamui/gen_qu.c`, one line marked as written by hand. The tool gap is one line in `backlog/open.md` (alias variants that depend on
  an unset register or frame word give no verdict).
