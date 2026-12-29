<p align="center">
  <img src=".github/images/cover.jpg" width="300" alt="The truth is buried in the execution. Follow the trace, nothing is truly opaque">
</p>

<h1 align="center">devmp</h1>

<p align="center">
  Turns functions virtualized by VMProtect back into native x64 code.<br>
  You give it a protected program and get the same program with real code in it again.
</p>

<p align="center">
  <img alt="Windows x64" src="https://img.shields.io/badge/windows-x64-0078d4">
  <img alt="tested on VMProtect 3.8.1" src="https://img.shields.io/badge/tested%20on-VMProtect%203.8.1-c0392b">
  <img alt="C++23" src="https://img.shields.io/badge/C%2B%2B-23-00599c">
  <a href="LICENSE"><img alt="GPL-2.0" src="https://img.shields.io/badge/license-GPL--2.0-3da639"></a>
</p>

![A C++ function with try and catch in IDA: the original, the same function under VMProtect, and what devmp makes of it](.github/images/exceptions.png)

<p align="center"><sub>A C++ function with <code>try</code>, <code>catch</code> and a destructor, decompiled by IDA. Casts are hidden.</sub></p>

## Try it

1. [Build](#build) `devmp.exe`. It is one file, there is nothing to install.
2. Run `devmp program.exe`, or drop the program on `devmp.exe` in the Explorer.
3. The result is `program.devirt.exe`, next to the original. The original is not changed.

<p align="center">
  <img src=".github/images/demo.gif" width="800" alt="The function under VMProtect in IDA, a run of devmp, and the same function afterwards">
</p>

It prints what became of every function:

```
> devmp demo.vmp.exe
demo.vmp.exe: looking for virtualized functions
  0x01100  native, 248 bytes, checked on 462 calls through 47 of its 47 instructions (1 s)
  0x01000  native, 56 bytes, checked on 462 calls through 11 of its 11 instructions (2 s)
  0x011e0  native, 176 bytes, checked on 457 calls through 33 of its 33 instructions (3 s)
  0x01180  native, 688 bytes, checked on 499 calls through 94 of its 94 instructions (14 s)
the code in the file gives the protected functions' answers on 1880 call(s)
demo.vmp.devirt.exe: 4 of 4 functions native; the VM is gone (14 s); log in demo.vmp.devirt.log
```

## Examples

IDA shows the same function three times: from the original program, from the protected one, and from the file devmp made.

**A license check.**

![A function that checks a key and writes a license file: the original, a single jump into the VM, and the same checks and strings after devmp](.github/images/license.png)

**A search for a process.** Calls of the Windows API and the structure they fill are back.

![A function that looks for a process by its name with CreateToolhelp32Snapshot: the original, meaningless instructions under VMProtect, and the same loop after devmp](.github/images/process.png)

**Speed.** Two functions from open source libraries:

| | original | under VMProtect | after devmp |
| --- | --- | --- | --- |
| SHA-256 of `hello`, instructions executed | 4,154 | 1,622,535 | 4,441 |
| LZ4, time to compress 857 KB | 1.3 ms | 3.6 s | 1.5 ms |

The results are the same bytes.

## How it works

Here is what happens to a very small function, `( a ^ b ) + 7`:

![Five steps: the function, the 5,520 instructions VMProtect makes of it, the formula devmp gets out of them, the xor and lea LLVM compiles it to, and 472 calls that give the same result](.github/images/how.png)

Bigger functions go the same way, block by block, with their loops, calls and memory. devmp has no list of VM handlers to
recognize, so it does not matter that VMProtect makes new ones for every file.

If something is not understood, the function stays virtual and works as before. When no function needs the VM any more, its
section is erased.

The comparison is a test and not a proof. The report tells how many instructions of a function it went through.

## How well it works

I took programs devmp had never seen, protected random functions of them with plain virtualization and counted how many came
back as native code. That is the orange bar. Then I fixed what went wrong and ran the same programs again, that is the blue
one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/results-dark.svg">
  <img alt="Share of protected functions that became native, at the first try and now, by compiler" src=".github/images/results-light.svg">
</picture>

For a program of your own, expect something like the orange bar. A compiler devmp has not met yet will do worse at first, as
Delphi and Free Pascal did.

<details>
<summary>How the new code was compared with the original programs</summary>

The new functions were also compared with the original, unprotected programs, 1.2 million runs of 1,631 functions. Four of
them differ from the original, in the upper half of a register or of a stack slot that the function leaves unused. The
protected program differs from the original there in the same way.

The comparison is as good as its inputs. In 1,087 of the 1,631 functions they reach every instruction, in 140 less
than three quarters. Big functions with many conditions are tested least.

</details>

## What it can do

| works | does not |
| --- | --- |
| loops, `switch`, recursion, calls of other functions and imports | 32-bit programs |
| pointers, globals, buffers, strings | packed files and import protection |
| SSE, `float` and `double` | x87, 256-bit AVX, `__vectorcall` with vectors, functions that return two `double`s in registers (Rust and GCC make some) |
| C++ `try`, `catch` and destructors, `__try` | some functions with exception handlers of their own, `setjmp` |
| code from MSVC, GCC, Clang, Rust, Delphi, Free Pascal | functions that follow very many pointers |

It has only been tested on VMProtect 3.8.1 so far. Other versions may work or may not, reports are welcome. The Ultra
mode (mutation and virtualization) works on my test programs, I have not measured it on programs by others.

Good to know: two plain reads of the same address become one, so code that relies on `volatile` without `lock` may
change.

## Usage

```
devmp program.exe [options]

--out <file>       name of the result, program.devirt.exe by default
--function <rva>   only this function, can be repeated
--skip <rva>       leave this function virtual, can be repeated
--jobs <n>         functions at a time, 4 by default
--partial          also replace functions that are only partly known, the rest of them runs in the VM
--verbose          print the log (it is always written next to the result)
```

A function can take minutes and a few GB of memory. devmp runs code of the file in an emulator and is not a sandbox:
use a virtual machine for files you do not trust.

## If something does not work

**A function stays virtual.** The program still works. The reason is printed next to the function. If it is not in the
table above, open an issue.

**The new program crashes or behaves differently.** That is a bug, please report it. To find the function, devirtualize
them one at a time with `--function`, or leave them out with `--skip` until the program works again. With the bad one
skipped, the rest is usable.

**devmp itself crashes.** It says which function it was at. Leave that one out with `--skip`, and please report it.

**No virtualized function is found.** The file is packed, or it is a version devmp does not know yet.

An issue needs the `.log` file that is written next to the result, and the address of the function. The best report has
the protected file too. If you cannot share it, protect a small program with the same function and settings and attach
that one.

## FAQ

<details>
<summary>Which versions of VMProtect does it work with?</summary>

I tested 3.8.1 and nothing else. There are no patterns of handlers in devmp, so a version close to that one has a chance. If
you try another one, tell me how it went.
</details>

<details>
<summary>Is the result the original code?</summary>

No. It does the same thing, but LLVM compiled it anew, so the instructions are different. Names and types are gone as in any
compiled program. If you have the symbols of the original, IDA still takes them for everything that was not virtualized.
</details>

<details>
<summary>Does it unpack, or restore imports?</summary>

No. It needs a file that is not packed and has its imports.
</details>

<details>
<summary>What about mutated functions?</summary>

They are taken like virtualized ones and come out clean. I have only tried this on small programs of my own.
</details>

<details>
<summary>Why does it take so long for one function?</summary>

Loops and conditions. Every way through the function has to be found, and the new code is checked on a few hundred calls. Use
`--function` if you only need one, and `--jobs` if you have the memory.
</details>

<details>
<summary>Will there be 32-bit?</summary>

Maybe later. x64 comes first.
</details>

## Build

Visual Studio 2022 17.14 or newer, CMake 3.25+, Ninja. From an x64 developer prompt:

```
git clone --recursive https://github.com/w1lliam1338/devmp.git
cd devmp
cmake --preset msvc
cmake --build --preset rel
```

The result is `build/msvc/rel/devmp.exe`, no DLLs needed. The first configure downloads LLVM 22.1.3 (822 MB).

The unit tests are off by default:

```
cmake --preset msvc -DDEVMP_TESTS=ON
cmake --build --preset rel
ctest --test-dir build/msvc -C rel
```

## License

GPL-2.0, see [LICENSE](LICENSE). Built on [Unicorn](https://github.com/unicorn-engine/unicorn),
[LLVM](https://github.com/llvm/llvm-project) and [Zydis](https://github.com/zyantific/zydis).

For research on software you own or are allowed to analyse.
