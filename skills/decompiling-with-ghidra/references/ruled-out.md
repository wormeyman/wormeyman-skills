# Ruled out (2026-11-12) - do not re-test without a new reason

Read this before suggesting any Ghidra tool, skill or MCP other than
`scripts/ghidra_decompile.py`.

- **REA** (`morluto/rea`): waits for Ghidra's full default analysis before answering
  and does not change analyzer settings, so it never got past the 2-hour analysis.
  6.9.0 added an opt-in checkpoint, but still runs the full analysis first.
- **skills.sh Ghidra skills** (mitsuhiko `ghidra`, trailofbits `ghidra-headless`, the
  zhaoxuya520 one): wrappers around the default analysis with a timeout, and none of
  them knows the traps in `traps.md`.
- **Jython**: Python 2.7, only an optional extension in Ghidra 12. Use PyGhidra.
- **Java GhidraScripts via analyzeHeadless** (a pre-script that sets the analyzers and a
  post-script that decompiles) work, but cost 30-60 s of start-up per run, and Ghidra
  refuses a script that has a copy in a parent folder with a misleading
  `Failed to find source bundle containing script`.
- **Ghidra's format-string analyzer on one function** (2026-11-13): run on just the
  target, it added no `printf` arguments, likely because DWARF-only analysis does not
  mark the format string as data.
- Worth a look later: **ReVa** (`cyberkaida/reverse-engineering-assistant`), an MCP
  server inside a running Ghidra, for working live in a session instead of batches.
