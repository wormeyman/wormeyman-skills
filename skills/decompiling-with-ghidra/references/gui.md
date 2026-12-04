# GUI steps (for a person at the desktop)

Read this when a person will use the Ghidra GUI. The command line is faster for the
agent itself.

1. Start Ghidra. Its heap defaults to a quarter of RAM (7.8 GiB on a 31 GiB box), which was
   enough. To raise it, add `GHIDRA_GUI_MAXMEM=16G` under Environment variables in the
   KDE menu editor (right-click Ghidra, Edit Application). Keep it well under free RAM.
2. File, New Project, Non-Shared. File, Import File, pick the binary (about 50 s).
3. Open it. When asked "Analyze?", click Yes, then **Deselect All**, then check only
   **DWARF**, **Demangler GNU** and **Apply Data Archives**. Analyze (4-5 min).
   **Ctrl+S** right away.
4. Press **G**, type the Ghidra address (file address + shift) or use the Symbol Tree
   filter. Press **D** on the first byte if it shows `??`. **Ctrl+E** opens the
   Decompiler if it is closed. Save again.

## What the GUI does not do by itself

The script handles these on its own; in the GUI they are the person's job:

- **The address shift.** For a position-independent (PIE) binary, Ghidra's address is
  the file address (what objdump prints) plus the shift: `0x100000` for 64-bit,
  `0x10000` for 32-bit. `import` prints it.
- **Disassembly.** Functions show as raw bytes (`?? 55h`) until you press **D** on the
  first byte (not F - the function exists).
- **Compiler clones.** GCC `[clone .isra.0]`-style copies, and clang functions marked
  `DW_CC_nocall`, take different arguments from their declaration. The GUI forces the
  declared signature on them, and the C looks right but is wrong.
- **Imported calls and calls that never return.** The PLT stays bare bytes, calls lose
  their arguments, and the C runs on past a throw (`__cxa_throw`, `std::__throw_*`,
  `exit`, `_Unwind_Resume`, `__stack_chk_fail`).

A project imported with the script and saved with `decompile --save` carries the clone
and no-return fixes for the functions decompiled.

## Watching a person drive it

A person can drive the GUI while Claude watches with screenshots (`spectacle
--background --fullscreen --nonotify --output <png>`, with `WAYLAND_DISPLAY` set to the
session's socket in `$XDG_RUNTIME_DIR`).
