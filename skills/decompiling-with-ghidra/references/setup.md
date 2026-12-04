# Binaries, setup and measured details

Read this before importing anything other than a 64-bit Linux ELF with DWARF, when
Ghidra, Java 25 or `llvm-dwarfdump` is missing, when the wrong Java starts, when uv
fails building JPype, or when checking the skill on a new machine or Ghidra version.

## Contents

- [Which binaries it fits](#which-binaries-it-fits)
- [Python, Java and machine notes](#python-java-and-machine-notes)
- [Checking the skill on a new machine](#checking-the-skill-on-a-new-machine)
- [Measured details](#measured-details)

## Which binaries it fits

Nothing here is specific to Factorio. What matters is the binary. Check it with
`file <bin>` (`with debug_info, not stripped`) or `readelf -S <bin> | grep debug_info`.

| Binary | Fit |
|---|---|
| Linux ELF with DWARF, C or C++, 64-bit | The case this was built for: fast import, names, types |
| Same, 32-bit | Works, and GCC's register-passing clones are handled. `main` came out unreadable (its stack-aligning start confuses Ghidra); other functions were fine |
| Linux ELF with symbols, no DWARF | Logic right, names right, argument types from C++ names. Fields show as raw offsets like `this + 8`. A static method gets a fake `this` (the header warns) |
| Stripped ELF | `FUN_00101540` names, no types, and `find` finds nothing, not even `main`. Pass addresses from objdump. Logic was still right on a small test |
| Windows PE | Not covered: debug info is a separate PDB, and names need Ghidra's Microsoft demangler |
| macOS Mach-O | Not covered: debug info usually sits in a separate `.dSYM` the script does not load |

Signatures from mangled names apply to C++ only. Plain C names carry no types.

## Python, Java and machine notes

- The script caps Python below 3.15 because JPype (PyGhidra's bridge to Java) had no
  3.15 wheel. uv otherwise picks 3.15 and fails building JPype (it needs Apache Ant).
- **Ghidra 12.2 needs Java 25** (`application.java.min=25` in
  `/opt/ghidra/Ghidra/application.properties`). It does not use the system default
  `java`. It uses the JDK saved in `~/.config/ghidra/ghidra_<version>/java_home.save`.
  On the test machine that file named Java 25 while `archlinux-java` defaulted to 21. If the
  wrong Java starts, fix that file or set `JAVA_HOME_OVERRIDE` in
  `/opt/ghidra/support/launch.properties`.
- Installing Ghidra needs sudo, so the user types the password. The
  `getting-command-output` skill covers doing that in a logged tmux window.
- The import is the only heavy step, so run it on the fastest machine available. The
  finished project folder can be copied to another machine and opened as is.

## Checking the skill on a new machine

To check the skill on a new machine or Ghidra version, build a small C++ program
with `g++ -O2 -g`, without `-g`, and stripped, and compare the C with the source.

## Measured details

- **A function whose signature step fails is still decompiled**, with the header
  `none (signature step failed: ...)`. On Factorio 2.1.23 the demangler threw
  `Name cannot be blank` on two `getOrCreate` templates, which used to end the whole
  batch. Its C reads like a stripped function: `param_1..N`.
- **A large batch is cheap.** All 786 map-gen functions of Factorio 2.1.23 (494 KB of
  code) decompiled in one call in 37 s on a 16-thread machine, median 3 ms each. The
  slowest was a 37 KB function at 5.7 s. Reading the C is the cost, not producing it.
