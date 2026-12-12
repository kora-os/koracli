# Agent Handbook: koracli

KoraCLI, KoraOS's shell, and MicroPython, its Python: one component of
kora-os/kora (a submodule there, beside `kernel`, `userland` and the
emulators). The kernel's handbook (`kernel/AGENTS.md`) describes the system:
syscalls, consoles, screens, signals, the SDK.

## Layout

- `src/koracli.c`: the console task (`koracli`), built with the kernel's SDK.
- `port/`: KoraOS's MicroPython port (the `micropython` program;
  `port/unix/koraos` is the unix variant the host tests run on).
- `third_party/micropython`: the vendored, pinned MicroPython subset.
- `koracli/`: KoraCLI's Python side, shipped as `sys:koracli`.
- `python/`: the library every MicroPython program finds (`sys:python`).
- `tests/micropython`: Python tests on the unix port
  (`tests/run-micropython-tests.sh`, with `KORAOS_KERNEL`, default
  `../kernel`, for libscreen's palette code).
- `tests/target`: the probes kora's smoke test runs on the target (`sys:tests`).
- `docs/koracli.md` is the user reference: every KoraCLI change updates it,
  with the differences between modes and dialects and the section status
  (planned or working). `project_doc/koracli-spec.md` and
  `project_doc/koracli-plan.md` are the spec and the steps.
- A change the smoke test should cover gets its step in kora
  (`tests/run-qemu-smoke.py`), in a branch of the same name as this one's;
  a change of a feature's status updates kora's `features.yaml`.

## Notes

- MicroPython (KoraCLI's Python) is vendored, a pinned subset, in
  `third_party/micropython` (`PROVENANCE.md`, upstream files unchanged);
  KoraOS's port is `port`, built by `cmake/micropython.cmake`
  into the `micropython` program (REPL, or `micropython script.py`; files,
  `os` and `kora` are the port's own; Ctrl+C is `KeyboardInterrupt`). Python
  code is tested on the unix port from the same tree
  (`tests/run-micropython-tests.sh`), not on CPython; the smoke test's
  Python probes (`tests/target/*.py`) ship in `sys:tests`.
- KoraCLI (`docs/koracli.md`, `project_doc/koracli-plan.md`) is `koracli`
  (`src/koracli.c`, the console task) running `micropython
  sys:koracli/main.py`; its Python side is `koracli/*.py`, shipped to
  `sys:koracli`. The `kora` module is `python/kora.py` (`sys:python`)
  over the C module `_kora` (`port/modkora.c`): `kora.run`,
  `kora.capture` and `kora.cmd` are Python; `!` lines are translated by
  `koracli/bang.py`; the built-in commands (`koracli/commands.py`)
  give objects that show as they list (`kora.Listing`, `File` from `dir`,
  `Volume`, `Assign`; `tests/micropython/koracli_commands.py`); `a | b`
  pipes objects between wrappers and a program's output as text
  (`kora._pipeline`, the filters `grep`, `head`, `tail`, `sort`, `wc` in
  `commands.py`; `koracli_pipes.py`); programs next to each other run
  together, joined by `_kora`'s pipes (`modkora.c`, a port each served
  with the jobs', no kernel pipe; `tests/target/pipeprobe.py`). Background jobs are `kora.Job`s (a job table in
  `kora.py` over `_kora`'s `execute`, `reap`, `wait` and `kill`; tested by
  `tests/micropython/kora_jobs.py` and `tests/target/jobprobe.py`). In
  KoraCLI their stdout and stderr come to `_kora` (`serve_jobs`, a port a
  job, served in `hal.c`'s waits and VM hook, a write answered once shown)
  and the shell prints them above the line being typed (`Editor.aside`);
  so does their stdin: a read waits in the job's slot until `_kora.fg`
  serves the job in front (`job.fg()`, OS mode's `fg`), its reads from
  KoraCLI's own (`kora_input_take` in `hal.c`). The editor is pure Python over key
  events and tested on the unix port (`tests/micropython/koracli_editor.py`); its full-screen
  style (`config.editor = "full"`) reads the screen back through
  `kora.screen_line` and is tested over a stand-in terminal
  (`koracli_fullscreen.py`). Help is one text file,
  `koracli/help.txt` (shipped with `sys:koracli`), read by
  `helptext.py` for `help()`, `?`, BASIC's `HELP`, OS mode's `help` and F1,
  which shows it in the console's panel (`CON_PANEL`, `console.c`, laid
  out by `helppanel.py`, `koracli_panel.py`);
  `koracli_help.py` checks that every keyword and prompt name has an entry,
  so a new keyword or name needs one. Classic BASIC is
  `koracli/classic.py`, a dialect over `basic.Runtime` (what the
  dialects share: the run, the stack, DATA, CONT, Python's variables, the
  program commands; tested under a toy dialect in `koracli_runtime.py`),
  loaded when BASIC is first used and tested with type-in listings on the
  unix port (`tests/micropython/koracli_basic.py`). Its lines are compiled
  to Python the first time they run (`classic.py`'s `Translator`, one
  function per line kept with it; `config.compile_basic`; step 8d), so the
  closures and the Python must stay alike: `koracli_compile.py` runs every
  program both ways. BBC BASIC's lines are too (step 8e, `bbc.py`'s
  `Translator`, `koracli_compile_bbc.py`); what both Translators share is
  `basic.LineTranslator`. KoraOS's MicroPython keeps its frames on a pystack
  (`mpconfigport.h` says why). Its variables are
  KoraCLI's Python namespace (spec §7, `koracli_shared.py`); SAVE, LOAD,
  RENUM and AUTO are tested in `koracli_files.py`. BBC BASIC is
  `koracli/bbc.py`, a second dialect over `basic.Runtime` (F4 in
  BASIC mode switches), tested in `koracli_bbc.py`. Classic BASIC's
  graphics are GW-BASIC's, parsed in `classic.py` and drawn on the canvas
  by `koracli/classicgfx.py`, tested in `koracli_graphics.py`. BBC
  BASIC's graphics are BASIC V's, parsed in `bbc.py` as VDU codes and drawn
  by `koracli/bbcgfx.py` (the VDU driver: graphics units, PLOT codes,
  GCOL actions through `_canvas`'s `combine`, VDU 5), tested in
  `koracli_bbc_graphics.py`. KoraCLI's settings are `config`
  (`koracli/config.py`, no kernel calls, tested on the unix port in
  `koracli_config.py`; `shell.py` applies them): read at start from
  `s:config.py` (`config.save()`) and the startup file `s:startup.py`, run
  in KoraCLI's namespace; `s:` is `sys:s`, assigned by init, shipped with a
  `README.TXT` only. The function keys are `config.keys`, F1 to F12. Every KoraCLI PR
  updates `docs/koracli.md` and the `koracli` category of `features.yaml`.
