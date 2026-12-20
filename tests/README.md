# Tests

## MicroPython tests (`tests/micropython/`)

Python code for KoraOS runs on the host on MicroPython itself, not CPython:
the unix port of the vendored MicroPython (`third_party/micropython`), built
with KoraOS's variant (`port/unix/koraos`), which has the
language of KoraOS's port. Each `NAME.py` there must print exactly
`NAME.py.exp`:

```bash
tests/run-micropython-tests.sh
```

| Test | Covers |
|------|--------|
| `basics.py` | The interpreter runs a script: integers past 64 bits, floats, generators, dicts, formatting, exceptions, Unicode string lengths |
| `kora_screen.py` | The console's text read back (step 6b, `python/kora.py`): `kora.screen_line` over a stand-in for `_kora.row`, joining the rows a line wrapped across (from any of them, the cursor's row by default, down to the grid's last row, past its top); `row`, `cursor` and `screen_line` are None on the host |
| `kora_jobs.py` | Background jobs (step 7a, `python/kora.py`) over a stand-in `_kora` (programs started, ended by the test): `run`, `capture` and `!cmd &` giving `kora.Job`s (pid, command with a quoted word, running, status, repr), `kora.jobs()` in the order started, `kora.reap()` giving each ended job once, `wait()` (its status; Ctrl+C stopping it with the job still running), `kill()` (True, then False; one that ended first), neither reported; a pid without a Job, a wrapper run in front, `!nosuch &`; the prompt's `[pid] done, exit N` and OS mode's `jobs`; `help(job)` by its type; their output (step 7b): `.output` (the last `OUTPUT_KEPT`), whole lines for the shell, a job's last line at its end, a wait whose output fills what `_kora` holds, lines not shown trimmed, the prompt's output before its `done` lines, `shell.show_output` aside and held while the cursor is out on the screen, the writes answered once shown; their input (step 7c): `job.waiting`, the note `[pid] waiting for input` once, `fg()` printing what waited (the job's unended line too) and giving its status, not reported, OS mode's `fg` (the last waiting, else the last started, by pid, its mistakes) |
| `kora_machine.py` | `kora.Machine` (`python/kora.py`, step 4b): the board, revision, RAM and peripheral base a Pi 3 and virt report, the region holding an address (edges included, nothing past the map), the map printed; `kora.machine` is None on the host |
| `koracli_pipes.py` | Pipelines (steps 8b1 and 8b2, `koracli/bang.py`, `python/kora.py` and `koracli/commands.py`): `|` parsed into stages, where `<` and `>` may go and the mistakes, the Python a `!` line becomes, OS mode's line; pipelines over a stand-in for programs: a program's output to the filters, its core and status, `File`s through `grep`, `sort` and `head` staying `Files`, `< file` into a filter, `>` and `>>` from a wrapper, `x = !a \| b`, the refusals (a pipe into a wrapper that does not read one, `&` ending with a wrapper), nothing run when one is refused, a program that does not start named; over a stand-in for `_kora.execute` (8b2), programs next to each other in one run, a wrapper's result as their text (a str as it is), `<` to the first program and `>` from the last, a run captured before a wrapper, `&` with the programs at the end (a `Job` with the whole line); a wrapper of one's own with `pipe=True`, filters from code |
| `koracli_compile.py` | Classic BASIC's lines compiled to Python (steps 8d1 and 8d2, `koracli/classic.py`'s `Translator`, `basic.Runtime`'s run of line functions): every program run as closures and as Python, printing the same: operators and precedence, `%` and its overflow, strings, `IF`/`THEN`/`ELSE` nested and with line numbers, `GOTO`, `GOSUB`, `RETURN`, `FOR`/`NEXT` (STEP down, `NEXT I,J`, in one line and over several, inside `IF`), `NEXT WITHOUT FOR`, `END`, `STOP` and `CONT` mid-line, errors and their lines; arrays (dimensions, strings and %, without DIM) and their mistakes, the built-in functions and their mistakes, `PRINT` (zones, `TAB`, `SPC`, what came before an error), `WHILE`/`WEND` and their mistakes, `ON GOTO`/`ON GOSUB`; the statements still closures, a break mid-line and `CONT`; then the line functions made, `set_python`, Python's variables and lists read again after `SYS`, BASIC's written to the namespace, an edited line compiled again |
| `koracli_compile_bbc.py` | BBC BASIC's lines compiled to Python (steps 8e1 and 8e2, `koracli/bbc.py`'s `Translator` over `basic.LineTranslator`): every program run as closures and as Python, printing the same: integers wrapping in 32 bits, `*` of integers too big becoming a real, reals kept finite, `/`, `^`, `DIV`, `MOD`, shifts, the logical operators, comparisons, joins, and their mistakes; `=`, `+=`, `-=`; `IF` on one line and over several; `GOTO`/`GOSUB` to a line or a computed one; `FOR`/`NEXT` (a `NEXT` alone after its line's `FOR` or another's); `REPEAT`/`UNTIL` and their mistakes; `STOP` and `CONT`; procedures, `LOCAL`, a recursive `FN`, a Python `FN`, `ON ERROR`; Python's variables read, newer ones after a Python `FN`, BASIC's written to the namespace; step 8e2's: the built-in functions and their mistakes, array elements read and written (`+=`, `-=`, made without a `DIM`, out of range), `PRINT`'s fields, `@%`, `~`, `TAB`, `SPC` and an FN's value of either kind, `WHILE`/`ENDWHILE`, `CASE`, `IF` over several lines, `ON GOTO`/`ON GOSUB` with `ELSE` and computed lines, and the calls (parameters, `RETURN` parameters, `LOCAL`, recursion, wrong arguments) |
| `koracli_panel.py` | The F1 help panel (step 8c, `koracli/helppanel.py`) over stand-ins for `kora.panel` and `kora.size`: its width for a grid, `help.txt`'s lines wrapped to it, an entry as pages as tall as the grid (title, border, keys), F1 opening the overview or an entry, F1 again paging then closing, another word replacing it, `close()`, no panel (too narrow, not KoraCLI's console) meaning F1 prints, `refresh()` after the grid's size changed |
| `koracli_commands.py` | Objects from the built-in commands (step 8a, `koracli/commands.py` and `python/kora.py`): `kora.files()` over a directory made in `/tmp` (the directories first, each group by name; `File`'s path, size, dir, str and repr), the listing and its summary line, relative paths and how they are joined, `!dir` and its mistakes, `x = !dir`, `{files}` giving paths; `volumes` and `assign` as `Volume`s and `Assign`s over a stand-in for `_kora`'s lists, shown as before; `pwd`'s str; an empty list showing nothing |
| `koracli_bang.py` | KoraCLI's `!` (`koracli/bang.py`) and kora's command helpers (`python/kora.py`, loaded without `_kora`): words, quotes, `{expr}` with `{{ }}`, errors, redirection glued or not, `&` and `@N` only as bare trailing words; `!` lines translated at a statement's start and not inside brackets or comparisons, capture by assignment; the arguments at run time (a list alone expanded, a value joined into a word, a list inside a word refused); wrappers registered, found, never for a path, run and captured, shown at the prompt, listed and taken away; the captured `str` |
| `koracli_basic.py` | KoraCLI's Classic BASIC (`koracli/classic.py`, `basic.py`): the program store (keywords in capitals, `?` as PRINT, a number alone deleting its line, line numbers to 63999); numbers as PRINT and STR$ give them; `VAL` and INPUT's numbers; type-in listings whose output (`.exp`) is what a C64 would print: loops, zones, TAB and SPC, operator precedence, names containing keywords, case, GOSUB, ON, IF with ELSE, arrays, DATA with READ and RESTORE, DEF FN, the string and number functions, WHILE and WEND, integers and SWAP, a sieve and a bubble sort; the errors by line; lines typed without a number (GOTO, RUN 30, STOP and CONT, LIST ranges); ESC as a break and CONT, which an edit stops; INPUT with `??`, REDO FROM START and EXTRA IGNORED; GET |
| `koracli_bbc.py` | KoraCLI's BBC BASIC (`koracli/bbc.py`): the program store (abbreviations written in full, not in strings or REM; small letters are names), numbers in `@%`'s formats (integers whole, nine digits, exponents from 1E9 and below 0.1, F and E, STR$), type-in listings with what BBC BASIC V prints (PRINT's fields, `;`, `'`, `~`, TAB and SPC; DIV, MOD, wrapping `+`, `*` becoming real, hex and binary, shifts, the bitwise operators, NOT's precedence, `+=` and `-=`; the functions with and without brackets; GOTO, GOSUB, ON with ELSE, FOR, IF with and without THEN, a computed GOTO; DATA to the line's end; arrays and SWAP), No such variable and A% to Z% kept by CLEAR, case-sensitive names, BBC's errors with ERR and ERL, STOP and Escape with CONT, INPUT's prompts and INPUT LINE, INKEY, INKEY$ and GET$, Python's variables read and written by exact name, LIST's columns and ranges; the constructs over several lines (IF THEN with ELSE and ENDIF, CASE with WHEN, OTHERWISE and ENDCASE, REPEAT UNTIL, WHILE ENDWHILE: nested, on one line, a statement after REPEAT without a colon) and each one's mistakes; PROC and FN (parameters, LOCAL, RETURN parameters, recursion, one-line and string FNs, loops left in a call, END inside one), the calls' mistakes, Python's functions standing in for undefined ones, ON ERROR with ERR, ERL and REPORT, ERROR, ON ERROR LOCAL with LOCAL ERROR, and ESC caught once but not twice within a second; star commands and OSCLI (BBC names mapped, a stand-in host), SAVE, LOAD and CHAIN (A% to Z% kept, LOAD in a program ending it, a Classic file raising OtherDialect, a bad file), RENUMBER (joined keywords, ON's lists, a computed GOTO left alone, Failed at), AUTO and LISTO |
| `koracli_shared.py` | The variables Python and Classic BASIC share (spec §7): BASIC's writes in the namespace with Python's types under the spelling first written, a name Python has written by BASIC, Python's names read exactly then without regard to case, `?AMBIGUOUS NAME`, collisions kept apart in BASIC, Python's changes seen at the next read, the type rules (int, bool, a dict, an int too big for `%`), arrays as lists (DIM, Python's lists read and written, nested, too few indices), FOR's variable, FN's parameters, CLR taking away only what BASIC made, SYS calling a function, an OS command, nothing, a function that raises and one that makes a name |
| `koracli_memory.py` | Classic BASIC's machine access (step 4c) over a stand-in `_kora` (RAM, a device register that counts its reads, one that faults, machine code understood from `mov w0, #n`): PEEK and POKE (hex addresses, toward zero, keywords without spaces, a name starting with POKE), values and addresses refused as ILLEGAL QUANTITY writing nothing, a fault printed and a FAULT error with the program kept and CONT refused, machine code poked in from DATA and run by USR and SYS, an undefined instruction, eight arguments (signed and unsigned 64 bits) and too many, a string argument, a device as code, SYS "name" still Python's, WAIT with and without XOR, a mask that cannot match, ESC in a WAIT and CONT after it, no memory access at all; BBC BASIC's (step 4d): `DIM P% n` (a string or a negative size refused, RUN giving the bytes back), `?`, `!`, `\|` and `$` read and assigned, unary and binary, little-endian and unaligned, `$` to the CR and writing one, the low byte, `+=` through `!`, precedence, too long a string or a character past 255, a type mismatch, addresses refused (`Bad address`) and from 2^31 (negative integers), machine code written with `!` and run by USR and CALL, A% to H% zero-extended and x0 back as 32 bits, CALL's parameters refused, a fault as an error and caught by ON ERROR (REPORT$, ERL), SYS calling Python and refusing a number |
| `koracli_gpio.py` | GPIO (step 4e): `gpio.Pins` over a stand-in for a Pi 3's and a Pi 4's GPIO registers (each write in order, a level register following GPSET and GPCLR): an output in GPFSEL with the pins beside it kept, driven and read back (`True` and `False` too), an input with a pull clocked in on the Pi 3 (GPPUD, GPPUDCLK0, both cleared) and set in GPIO_PUP_PDN_CNTRL on the Pi 4, pins 14 and 15, 28 and -1 refused, bad levels, modes, pulls and argument counts, nothing written for a refused call, `NoGPIO` on virt and on the host; Classic BASIC's PIN (`PIN n = v` with any value but 0 high, a comparison as the value, toward zero, OUT, IN with UP and DOWN in any case and crunched, the errors, a name starting with PIN, a loop, NO GPIO by line) and BBC BASIC's (TRUE, `PIN n` without brackets, `Bad pin`, small letters as names, `No GPIO` caught by ON ERROR) |
| `canvas_surface.py` | The palette surface (step 5c): `_canvas.Surface` (`port/modcanvas.c`, compiled into the unix port by `unix/koraos/canvas.c`), no screen on the host: VGA's palette, colours set and `vga()` again; sizes, colours and arguments refused; `framebuf` drawing on `s.buffer` (GS8); flood fills inside and outside a box, from outside the surface, with a border (a line of the fill's colour stopping it); the indexes rendered through the palette into a bytearray with a wider pitch (8x8 text, a redefined colour, the padding untouched), a rectangle clipped to the surface, pitches and buffers refused; `resize` giving new indexes |
| `koracli_sound.py` | Sound in both BASICs (step 5i) over a stand-in for the synth module: Classic BASIC's SOUND (hertz and ticks, 32767 a rest, above 24000 at the top, 0 stopping it, the next SOUND waiting until one is left, the limits, a crunched name) and BEEP; BBC BASIC's SOUND (pitches in quarter semitones, amplitudes, envelopes loud, for ever, flush, sync, hold, the noise's eight kinds and channel 1's rate, values as bytes), SOUND ON and OFF, ADVAL(-5) to ADVAL(-8) and the others 0, errors and small letters; a program in each |
| `synth_sound.py` | Sound from Python (step 5h, `sys:python/synth.py`) over a stand-in for `_kora`'s sound calls: the notes `sound()`, `rest()` and `quiet()` queue (hertz to millihertz, seconds to milliseconds, `None` for ever, volume, voice, noise, flush), `notes()` and `info()` (the jack, and HDMI with it), arguments refused before anything is played, and no sound device (silent, arguments still checked) |
| `canvas_draw.py` | The canvas from Python (step 5d, `sys:python/canvas.py`), no screen on the host: drawing before `mode()` opening a 320x200 canvas, `mode()` clearing and putting VGA's palette back; points, lines, rectangles, circles and ellipses (filled too), flood fills with and without a border, 8x8 text, `point()` off the canvas, each as indexes and with the rectangle it marks to show (`_surface.flush()`); the background and `cls()`, the palette redefined and put back (all of the canvas to show), `autoshow(False)` and `show()`, `frame()` showing what was drawn (its wait is a sleep here) and opening no canvas, colours and arguments refused, `running()` and `at_prompt()` |
| `koracli_bbc_graphics.py` | BBC BASIC's graphics (step 5f, `koracli/bbcgfx.py`) on the canvas, looked at through its indexes in pictures of its corner and through `POINT`: every `MODE`'s size, colours and palette (text modes closing it, `Bad MODE`, drawing without one opening `MODE 12`'s and keeping `ORIGIN` and `VDU 5`); `PLOT`'s lines (dotted, without first or last points), points, the background and inverse colours; `LINE`, `ORIGIN` and 16-bit coordinates; `GCOL`'s eight actions, EOR shapes plotting each pixel once, colours wrapping at the mode's; `COLOUR`'s three forms, `VDU 19` and `VDU 20`; triangles, rectangles, parallelograms, the four row fills, both floods; circles, upright, slanted and sheared ellipses, arcs, segments and sectors; `RECTANGLE ... TO` copying and moving; `VDU` bytes and words, sequences over two statements, cursor and text codes; `VDU 5`'s text, ending with the command and before an error; a program, abbreviations, crunched lines, names starting with the new keywords; Python's canvas seen in units; `WAIT` (what was drawn shown, after THEN, with no canvas) and `WAIT n` |
| `koracli_graphics.py` | Classic BASIC's graphics (step 5e, `koracli/classicgfx.py`) on the canvas, looked at through its indexes in pictures of its corner and through `POINT`: `SCREEN`'s modes and sizes (CGA's colours in 1 and 2, pages refused, 0 closing it, drawing without one opening 320x200); `PSET` and `PRESET` with `STEP`, rounding, off the canvas; `LINE` from the last point, boxes, filled boxes, styles (`&HF0F0` and -3856) and a styled box; `CIRCLE` whole, flatter and taller, arcs with and without radii; `PAINT` up to its colour and to a border; `COLOR`, `CLS 1` and `CLS 2`, `PALETTE`'s three forms; every `DRAW` command (`B`, `N`, `A`, `TA`, `S`, `C`, `P`, `M` both ways, `=name;`, `Xname;`) and its errors; `POINT(n)`; a program; names starting with the new keywords, crunched lines; Python's drawing seen by `POINT`; `WAIT` alone (what was drawn shown, after THEN, with no canvas) |
| `koracli_files.py` | Classic BASIC's files and line tools (spec §12), in a directory under `/tmp`: SAVE's file (the header, then the program as LIST shows it; `.BAS` added; a name with an extension; `,8`), LOAD replacing the program and clearing the variables, the header taken away, a program's own line 0 kept, a hand-written file (no header, blank lines, CRLF, keywords in any case), the file's mistakes (missing, no number, past 63999, an unknown dialect) leaving the program as it was, a BBC file raising OtherDialect for KoraCLI to ask, a missing name, a failed write; LOAD in a program chaining with the variables kept; RENUM (GOTO, GOSUB and ON's lists, THEN, ELSE, RESTORE, RUN, joined to the number or not, strings and REM untouched, line 0 staying, a line not there warned about, too big a number refused); AUTO (the next number, the line there, a number typed, the number alone ending it, past 63999) |
| `koracli_config.py` | KoraCLI's configuration (step 6a, `koracli/config.py`), in a directory under `/tmp`: the default keys giving the bars of every mode and dialect, Run hidden in OS mode, keys moved, taken away, with text and with a function, an action's repr; bad settings (dialect, mode, editor, prompt, font, display, keys, F13, keys not a dict) reported and back to their defaults; the text `config.save()` writes (only what is not at its default, a function key left out and named), read back the same, a missing file, a write that fails; the startup file run in a namespace, its names and settings there, its exception passed on |
| `koracli_runtime.py` | The runtime KoraCLI's BASIC dialects share (`koracli/basic.py`, `basic.Runtime`) under a toy dialect of a few words: lines run in order, GOTO, GOSUB and RETURN, FOR and NEXT, WHILE ending at the dialect's word, DATA in line order, the dialect's error and break messages, CONT after STOP and after a break (and not after a break in a line typed without a number), Python's values read and written through `Runtime.scalar` (a number converting, a string a type mismatch), SAVE with the dialect's header, RENUM through the dialect's references with its warning, LOAD refusing another dialect's file |
| `koracli_editor.py` | KoraCLI's editor and dispatcher (`koracli`, on the module path): a line that runs, a compound block that keeps one blank line and ends at the second, open brackets and triple-quoted strings going on, Ctrl+Enter, prefixed first lines running at Enter, the editing keys across a block's lines, block history by PgUp, PgDn and Up past the first line, Ctrl+D, F1, F2, the redraw of a wrapped line and the cursor moved back up; the dispatcher's routes in Python, BASIC and OS mode, compound statements, a block's value printed |

On the target, the QEMU smoke test runs `micropython` in the shell and
types into its REPL (`print(1+1)`, big integers, a float), ends it with
Ctrl+D and checks the shell's console is cooked again. It presses Ctrl+C at
the REPL's prompt (a new line, twice, and the REPL lives) and in a loop
typed there (`KeyboardInterrupt`). Then it runs the Python probes the image
carries in `sys:tests` (from `tests/target/*.py`): `mpprobe.py break` catches
Ctrl+C in a loop and in a sleep and ends with 130 on one it does not catch;
`mpprobe.py repl` runs `kora.repl()`, KoraCLI's fallback, until Ctrl+D;
`mpprobe.py files` checks `sys.argv`, `sys.path` and a module beside it,
`os` over volumes and assigns, `kora`, `time`, a 3 MB allocation on the
growing heap and the stack check, writes, reads, renames and removes files
where the boot volume is writable, and ends with `sys.exit(3)`.
`memprobe.py` checks memory and machine code from Python (KoraCLI step
4b): `kora.machine` (a buffer's address in RAM), peek and poke in 8, 16, 32
and 64 bits on a bytearray (values that do not fit refused), addresses
outside RAM and the devices refused, code read but not written, an
unaligned access to a device raised as `kora.Fault` (reading and writing;
an older QEMU, such as CI's 8.2, lets the read through and the probe says
so),
and machine code from a buffer, with up to eight arguments, poked in and
rewritten, and faulting (an unmapped load, UDF, BRK, a jump to nothing),
the script going on. In KoraCLI, the smoke test peeks a bytes object and
sees a fault at the prompt as an exception.
`gpioprobe.py` checks GPIO from Python (KoraCLI step 4e): on raspi3b and
raspi4b pin 17 an output in GPFSEL1 with the pins beside it kept, driven
high and low and read back, an input again, pin 4's pulls (read back on
the Pi 4), pins 14, 15 and 28 refused writing nothing; on virt `NoGPIO`.
Run on a Pi, it is part of the hardware test. In KoraCLI, the smoke test
drives pin 17 with `PIN` in both BASICs (`No GPIO` on virt).
`soundprobe.py` checks sound from Python (KoraCLI step 5h): under QEMU no
device, `sound()` silent and `_kora`'s calls refused; notes out of range
refused by `synth` and by the kernel; on a Pi, a C major scale on voice 1
with a noise beat on voice 0 played out, a chord on voices 1 to 3 in
sync, a voice's queue of 16 notes
behind one for ever, and `quiet()` emptying every voice. Run on a Pi, it
is part of the hardware test.
`jobprobe.py` checks job objects from Python (KoraCLI step 7a):
`kora.run(..., background=True)` giving a Job listed by `kora.jobs()`,
`job.wait()` sleeping until a job (the script again, as `jobprobe.py
sleep`) ends with 5, a wait on `conprobe hang` stopped by the smoke test's
Ctrl+C with the job still running, `job.kill()` and nothing left for
`kora.reap()`; with `kora.serve_jobs()` (step 7b) the sleeper's output in
`.output` and `new_output()` (its last line, without a newline, ended), and
a flood of 100 KB waited for past the 64 KB `_kora` holds. `jobprobe.py
ask` (step 7c) asks a question and reads a line, which waits for `fg` in
the background.
`pipeprobe.py` checks pipes between programs (KoraCLI step 8b2,
`_kora.execute` with a list of programs): `echo | cat` captured, text fed
to `cat`, three programs, 100000 bytes through `cat | cat` unchanged, a
file as the first one's stdin, a reader that ends without reading
(`echo`) ending the writer that floods it (the script again, as
`pipeprobe.py flood`), a program that does not start (its index in the
`OSError`, the others ended), a pipeline in the background waited for,
and one that never ends killed with its first program, no member left for
`reap()`.
`canvasprobe.py` checks the palette surface on a screen (KoraCLI step 5c):
`framebuf` draws 320x200 indexes (VGA's blue, a white box flood filled
red, a colour redefined, yellow text) and `_canvas` shows them on a screen
of their own; the smoke test checks a screendump (the manager scales it 3
times between black bands), presses Meta+M and Ctrl+C to end its wait, and
the probe resizes the surface to 160x100, shows it, closes it and finds
`show()` refused after.
The `koracli config` step (KoraCLI step 6a) finds `s:` in `assign`'s list,
gives F9 text (`!echo f9 key` and Enter) and F10 a function, presses both,
sets a bad `config.mode` (reported) and `config.ready = "Ok"` (BASIC's F4
prints it); when the boot volume is writable (the ramdisk) it writes
`s:startup.py` and saves the settings (F10's function named as not saved),
and the last step's restart shows the startup file's line and F9's text
again.
The `koracli screen` step (KoraCLI step 6b) prints a line three characters
wider than the grid and reads it back with `kora.screen_line` as one line
of two rows, the cursor at the start of the next row (`kora.cursor`, an
empty `kora.row()`), then reads back `!echo`'s output, which KoraCLI never
saw, with `kora.row`.
The `koracli full-screen editor` step (KoraCLI step 6c) turns on
`config.editor = "full"` in Python mode, goes Up to `print(v + 1)`, changes
it to `print(v + 2)` there and presses Enter (43 printed, the changed row
read back in place); then lists a program, changes its line 10 in place and
runs it, in whichever dialect is in use, and goes back to the line editor.
The `koracli help` step (KoraCLI step 6d) asks for help each way: `help(plot)`
and `circle?` in Python, `%HELP GCOL`, F1 on `sound` (its entry, then the
line typed back at the prompt) and `help pin` in OS mode, each checked by a
line of its entry.
The `koracli jobs` step (KoraCLI step 7a) runs `jobprobe.py` in OS mode
(`job.wait()` woken by a job's end, a wait on `conprobe hang` stopped by
Ctrl+C, the job killed), then at the prompt keeps `j = !conprobe hang &`,
sees it in OS mode's `jobs`, kills it with `j.kill()` (no `done` line at
the next prompt) and checks that `kora.jobs()` is empty; then (step 7b)
starts `jobprobe.py tick &` and types a line while its ticks come, each
printed above the line, which is drawn again under it, runs whole and
finds the ticks in `j.output`; then (step 7c) starts `jobprobe.py ask &`,
sees `[pid] waiting for input` above the prompt, brings it to the front
with `j.fg()`, answers its question and gets its status (3); and in OS
mode `fg` brings `conprobe hang &` to the front, where Ctrl+C ends it
(`exited with -9`), with no job left in `jobs`.
The `koracli pipes` step (KoraCLI step 8b2) runs `pipeprobe.py` in OS
mode, then `dir /bin | grep hel | cat` (a listing as text into a
program) and `echo piped along | cat &`, whose output and end come above
the prompt, with no job left in `jobs`.
The `koracli basic compiled` step (KoraCLI steps 8d and 8e) runs a
Classic BASIC program with a loop in one line, one over three lines and a
`WHILE` loop over an array, then a BBC BASIC one with integer and real
`FOR` loops, a `REPEAT` loop and a `WHILE` loop over an array, each as closures
(`config.compile_basic = False`) and as Python, checks the sums are the
same and prints both times (`TI`) to the log.
The `koracli canvas` step draws on the canvas (KoraCLI step 5d) at
KoraCLI's prompt in Python mode, a disc, a line and text, and checks a
screendump: the canvas stays in front after the command. The next command's
first key brings KoraCLI back (the manager's `in front (koracli)` line).
While a command waits in `input()` with the canvas in front, the keys
typed reach it and the canvas stays in front (a second screendump); ESC
and Ctrl+C break a loop drawing on the canvas.

The `koracli frames` step waits for frames in the three languages (`frame()`,
`WAIT`): 60 take about a second, what is drawn after one shows before
`input()` waits, pictures painted red before each is done are only ever seen
whole (the machine stopped for each screendump), and ESC stops a `WAIT`.

The boot lines include the kernel's `video: display 1024x768 (the default)`
and `video: no EDID from the monitor` (QEMU has neither a monitor nor the
firmware's answer), and the `display` step runs the tool: the size, the
shell's screen, no EDID, and `display edid` ending with 1. After the fonts,
`display 512x384`, `320x200` and `640x480` resize the shell's screen: the
grid's size (`conprobe size`) and screendumps of the scaling (2x2 and 3x3
blocks, the 320x200 screen's black bands and where its bar is), then a
refused size and `display full`. The `sound` step runs `tone` and `tone
info`, which say there is no sound device (the audio jack is started on
a Pi only) and end with 1, then `soundprobe.py`.


## On the target

The probes in `tests/target` ship in `sys:tests`; kora's smoke test
(`tests/run-qemu-smoke.py` there) runs them and drives KoraCLI on QEMU. A
change it should cover gets its step in a kora branch of the same name as
this one's.
