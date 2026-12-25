# qdx-ir

Explore what the [qdx](https://github.com/qdx-lang/qdx) compiler does to a program. `qdx-ir` is an ordinary qdx program that takes the compiler as a library, pinned in `qdx.lock`, and runs its passes one at a time. Installed on `PATH`, it runs as `qdx ir`, since `qdx` runs `qdx-<command>` for any command that is not its own.

## Build, test and install

`qdx-ir` is built with the qdx of the checkout its compiler library comes from, which `qdx.lock` names as `../qdx/compiler`.

```sh
qdx build . -o build/qdx-ir
qdx test .
ln -s "$PWD/build/qdx-ir" ~/.local/bin/qdx-ir
```

After the compiler changes, take its new state and build again.

```sh
qdx update compiler
qdx build . -o build/qdx-ir
```

It finds that checkout from its own place, through the `compiler` line of the `qdx.lock` beside its `build/`, and reads `std` from there, so it runs from any directory and always pairs its compiler library with that library's own `std`.

## Usage

`qdx ir` has two static commands that take `<program> <function> [--pass <name>]` and two dynamic commands that take `<program> [--test <name>] [-- <arguments>...]`.

### Show a function after each pass

```sh
qdx ir show <program> <function> [--pass <name>]
```

Shows the function after lowering, then names each optimiser pass in order. A pass that changes the function prints it again, and one that leaves it as it was prints `unchanged`. A function a pass removes, as inlining does, is reported as gone. With `--pass <name>`, it prints only the function before and after that pass. The function is named as in the source, as `twice`, which also shows its copies for each type and the variants passes make, or by its whole label, as `twice@sample`.

```sh
cd ../qdx
qdx ir show compiler tokenize
qdx ir show compiler tokenize --pass unbox
```

The program is named from the directory it runs in, as with `qdx build`. The passes and their order come from `passes@compiler/ir`, the list the compiler's own `optimise` runs, so a pass added to the compiler shows here after `qdx update compiler`.

### Explain why a pass made its decision

```sh
qdx ir explain <program> <function> [--pass <name>]
```

Explains pass decisions on a function. Today it supports `unique` (the default when `--pass` is omitted), which lists each `Vec` update in the function as the `unique` pass sees it, and says whether it updates in place or copies. For one that copies, it follows the `Vec` back through records, calls and callers, and prints only the paths that end at a cause, on a line starting with `CAUSE`. A cause is a place where something else still reads the `Vec`, or where `unique` stops following it. The function is named as for `show`, after the passes before `unique`, so one that inlining removed is not found.

### Find a pass that changes a program's output

```sh
qdx ir bisect <program> [--test <name>] [--timeout <ms>] [--check-file <path>] [-- <arguments>...]
```

Compiles and runs the lowered IR and the fully optimised IR from memory with the same arguments, comparing exit status, standard output, standard error and timeouts. `--test <name>` bisects one `test` of the program directly instead of `main`, `--timeout <ms>` sets the per-run limit (by default scaled from the lowered run with a 5 second floor), and `--check-file <path>` also hashes and compares the file written at `<path>` after each run (useful for compiler self-compilation checks). When lowered and optimised match, it exits with 0. When they differ, it binary-searches only the passes that changed the IR, then binary-searches the functions changed by that pass (grouping any signature-changed function with its callers so passes such as `unbox` stay valid), checks whether the culprit reproduces on its own or finds an interacting earlier function, prints the IR before and after the pass, and exits with 1.

### Measure each pass's instruction count

```sh
qdx ir measure <program> [--test <name>] [--ablation] [-- <arguments>...]
```

Measures the exact machine instruction count (`instructions`, `mem`, `branch`, `call`, `div`, `rep`) of each optimiser pass from memory, skipping passes that leave the IR unchanged. By default it prints the cumulative progression from `lowered` through every pass to `total`. With `--ablation`, it skips each active pass in turn (keeping every other pass enabled) to show its marginal effect on the final optimised program.
