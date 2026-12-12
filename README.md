# KoraCLI

KoraOS's shell: one prompt for Python, an OS mode and two BASICs (Classic,
GW-BASIC style, and BBC BASIC), with a canvas for graphics, sound, GPIO and
background jobs. It runs on MicroPython, vendored in `third_party/micropython`
with KoraOS's port in `port/`. The user reference is
[docs/koracli.md](docs/koracli.md).

It is one component of [kora](https://github.com/kora-os/kora), which builds
the whole system: work there, where this repository is the `koracli`
submodule beside `kernel`, `userland` and the emulators.

## Building

KoraCLI builds with the kernel's SDK (`cmake/koraos-sdk.cmake` in
[kora-os/kernel](https://github.com/kora-os/kernel)); `KORAOS_KERNEL` names a
kernel checkout, by default the sibling `../kernel`:

```sh
cmake -S . -B build -DKORAOS_KERNEL=../kernel
cmake --build build
cmake --install build --prefix stage   # bin/koracli, bin/micropython, koracli/, python/, tests/
```

## Tests

```sh
tests/run-micropython-tests.sh   # the Python tests on MicroPython's unix port
tests/check-console-fds.py       # stdin/stdout/stderr, not fds 0-2
```

KoraCLI is tested on QEMU by kora's smoke test.

## License

GPL-3.0-or-later, as KoraOS. MicroPython is under the MIT license
(`third_party/micropython`).
