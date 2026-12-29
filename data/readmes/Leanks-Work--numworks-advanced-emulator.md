# numworks-advanced-emulator

[![CI](https://github.com/Leanks-Work/numworks-advanced-emulator/actions/workflows/ci.yml/badge.svg)](https://github.com/Leanks-Work/numworks-advanced-emulator/actions/workflows/ci.yml)

[Version française](README.fr.md)

NumWorks calculators run custom apps, the `.nwa` files. The official offline emulator does not: it has no way to load them. So testing an app usually means plugging in a real calculator and reinstalling after each change.

This project runs `.nwa` files on your computer. Give it one app or twenty, and they appear in the calculator menu, under Settings.

**[Open the page](https://leanks-work.github.io/numworks-advanced-emulator/)** (nothing to install)

![The Snake example running next to its code](docs/screenshot.png)

## What it does

- Runs the real `.nwa` file, the one you install on the calculator. No recompilation and no special version.
- Puts the apps in the official NumWorks emulator, with its keyboard, its font and its Python scripts. Without the official emulator, a plain screen does the job.
- Keeps logs: what the app prints, why it crashed, in which function, and on which line if you compiled it here.
- Has a code editor. Write C, press Ctrl+Enter, the app starts. The compiler runs in the page, so this works on GitHub Pages too.
- Reloads an app when its file changes on disk (command line only).

## In the browser

Open the page and drop your `.nwa` files on it.

To get the real calculator around them, download the offline emulator from [numworks.com](https://www.numworks.com/support/handheld/emulator/) and drop the `.zip` on the page as well. It stays in your browser and is never uploaded. It is not included here because NumWorks does not allow redistributing it.

In the calculator menu, go down past the last row to reach your apps. Home closes the running app.

## From the terminal

You need [Node.js](https://nodejs.org) 20 or later.

```
npm install -g https://github.com/Leanks-Work/numworks-advanced-emulator/releases/download/v0.1.0/numworks-advanced-emulator-0.1.0.tgz
```

Then target one or more apps:

```
$ nwemu snake.nwa hello.nwa
snake.nwa: Snake, 9526 bytes of flash
hello.nwa: Hello, 8022 bytes of flash
http://127.0.0.1:33377/
Press Ctrl+C to stop.
```

The browser opens by itself. `nwemu` is short for `numworks-advanced-emulator`, both work.

The first time, add `--emulator numworks-graphing-emulator-26.3.0.zip`. It is remembered afterwards, and found automatically if it is in your Downloads folder.

Some apps read an external data file, such as a game ROM. Put it right after the app:

```
nwemu peanutgb.nwa --data game.gb
```

You can also compile and inspect apps without opening anything:

```
$ nwemu build snake.c --builtin
snake.nwa: 13184 bytes, compiled in 112 ms with the built-in compiler

$ nwemu info snake.nwa
snake.nwa
  name           Snake
  API level      0
  icon           yes
  flash          9526 bytes
  static RAM     2124 bytes
  external data  no

$ nwemu build broken.c --builtin
broken.c:2:17: error: expected ; before return
```

`nwemu --help` lists every option.

## When an app crashes

This code writes through a null pointer:

```c
static void hit(int *p) {
  *p = 1;
}
```

The Logs tab shows where it happened and who called it:

```
Test: crash, write to an invalid address 0x00000000
  in hit (main.c:4) (pc 0x90100206)
  called from main (main.c:7)
  r0  0x00000001  r1  0x00000000  r2  0x00000000  r3  0x00000000
```

The editor marks the line too. For an app compiled elsewhere you get the function name, without the line.

## The two compilers

| | Built-in | arm-none-eabi-gcc |
|---|---|---|
| Works on GitHub Pages | yes | no |
| Languages | C | C, C++ |
| To install | nothing | the Arm toolchain |
| Speed of the app | about half | full |

The local page uses `arm-none-eabi-gcc` when it finds it. You can switch in the Code tab.

The built-in compiler covers most of C99, bit-fields, `typeof`, simple inline assembly, and its own small C library (`printf`, `malloc`, `math.h`, strings). What to know before using it:

- `double` is treated as `float`. An app that needs double precision, or stores `double` values in a data file, needs gcc.
- No variable-length arrays, `_Generic` or complex numbers.

The `.nwa` files it writes also link with `nwlink`, the official install tool.

## Limits

- This is not a copy of the hardware. Speed depends on your computer, and timing is not cycle-accurate.
- Apps get 160 KB of memory (224 KB on the N0120). I could not find the exact amount a real calculator gives, so an app close to that limit should be tested on a real one.
- The official emulator is tested in version 26.3.0. NumWorks may change something in a later one; if so, the plain screen still works.
- I test the output with the official linking tool, but I have not installed it on a physical calculator.

## How it was checked

- The processor core was compared with Unicorn on 47,097 instructions taken from published apps. 47,089 match, and the 8 others come from the comparison setup.
- 52 of 54 published `.nwa` files start without crashing, including KhiCAS, Numcraft and Minesweeper. The two others use memory address 0, which is reported as an error.
- 750 random C programs give the same output with the built-in compiler and with gcc.
- 43 games from the open source NumPlay collection compile with it and run.

## Building it

You need Node.js 20 or later, and Zig 0.17.1 (`pip install ziglang==0.17.1` is enough).

```
npm ci
npm run build
npm test
node dist/cli.js build examples/snake.c --builtin
node dist/cli.js examples/snake.nwa
```

| Folder | Content |
|---|---|
| `core` | the Cortex-M7 emulator, in Zig, compiled to WebAssembly |
| `src/shared` | `.nwa` loading, system calls, keyboard, storage |
| `src/compiler` | the C compiler |
| `src/web` | the page |
| `src/cli` | the command line and its local server |
| `sdk` | `eadk.h` and the C library |

## License

MIT. This project is not affiliated with NumWorks. NumWorks is a trademark of its owner.
