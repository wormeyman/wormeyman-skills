# What the script fixes, and the traps it does not

Read this when the C is full of `in_RDI`, `in_RSI`, `extraout_RAX` or unexplained
`param_N`, when the C runs on past a `throw`, when an objdump address lands in the
wrong function, when you need the worked float examples, or before changing
`scripts/ghidra_decompile.py`.

## Contents

- [What the script fixes, so the C is not quietly wrong](#what-the-script-fixes-so-the-c-is-not-quietly-wrong)
- [Not fixed by the script: float width, order and NaN branches](#not-fixed-by-the-script-float-width-order-and-nan-branches)

## What the script fixes, so the C is not quietly wrong

1. **Addresses are shifted for position-independent (PIE) binaries.** Ghidra loads a
   64-bit PIE at `0x100000` and a 32-bit one at `0x10000`, so objdump's `0x24f4370` is
   Ghidra's `0x25f4370`. The script reads `ELF Original Image Base` and shifts for
   you, and `import` prints the shift. In the GUI, add it yourself.
2. **DWARF-only analysis names functions but does not disassemble them.** In the
   listing they show as raw bytes (`?? 55h`). The script disassembles from the entry
   point. In the GUI press **D** on the first byte (not F - the function exists).
3. **Factorio's debug info gave every function `void f(void)`.** Ghidra could not use
   its register locations, and the C filled with `in_RDI`, `in_RSI`, `extraout_RAX`.
   The DWARF options `Default Calling Convention` and `Ignore Parameter Storage Info`
   did not fix it (tested). The script keeps a real DWARF prototype when there is one,
   and only otherwise applies the one the C++ mangled name spells out, plus `this` for
   methods (Ghidra has no x86-64 `__thiscall`).
4. **Compiler clones take different arguments from their declaration.** At `-O2` GCC
   makes copies named like `Picker::wins(...) [clone .isra.0]` (also `.constprop`,
   `.part`, `.cold`, `.lto_priv`, and in C `sumpt.constprop.0.isra.0`) that pass a field
   instead of `this`, or split a struct into separate registers. Forcing the declared
   signature onto one gave C that looked right and was wrong (`(int)this < 0` for a
   plain `int`). Clang does the same with no name change: it dropped an unused first
   argument of `pick(int unused, int a, int b)`, so the DWARF prototype put `unused`
   where `a` really is. Clang marks such functions `DW_CC_nocall` in the debug info, which
   Ghidra ignores, so `import` reads the mark with `llvm-dwarfdump` (about 10 s on
   Factorio, which has none). For all of these the script lets the decompiler infer the
   arguments, and stores the result so callers pass the right ones. On 32-bit x86, GCC
   also passes a clone's arguments in EAX, EDX and ECX, so the script switches those to
   `__regparm3`. All of this matched the machine code on the test builds.
5. **Library calls and calls that never return.** DWARF-only analysis leaves the PLT
   (the jump table for imported functions) as bare bytes and does not know that
   `__cxa_throw`, `std::__throw_*`, `exit`, `_Unwind_Resume` and `__stack_chk_fail`
   never return. Then calls lose their arguments, and the C runs on past a throw into
   the next block's cleanup code. `import` turns every PLT entry into a function and
   marks Ghidra's list of no-return functions plus a few more, imported or not
   (Factorio's `_Unwind_Resume` is inside the binary). A plain name on that list only
   counts for a C function: Factorio's Lua has a C++ `panic` that returns, and it is left
   alone. A project made by an older version
   of the script gets this done in memory on each `decompile`, or once with `--save`.

## Not fixed by the script: float width, order and NaN branches

The rules are in `SKILL.md` under "Reading the C". These are the cases behind them.

- **Width.** In Factorio 2.1.23, `getRotatedVertices` showed `float` in the C where its
  disassembly works in f64 (2026-11-25).
- **Order.** Float addition is not associative, and Ghidra drops the grouping. In
  Factorio 2.1.23 `pow` printed `A + B + Y + C`, read as `((A+B)+Y)+C`, where the code
  computes `A + (B + (Y + C))`.
- **NaN branches.** In `If::run` it rewrote `ucomiss cond,0; ja then` as
  `!(cond <= 0)`, which reads as NaN taking the then-branch; in the code NaN takes the
  else-branch.
- Three of 71 functions read misled this way (2026-11-25).
