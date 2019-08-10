<h1 align="center">月</h1>

<h3 align="center">Build script</h3>

Tsuki doesn't use a build automation tool such as Make, instead a Python 3.6+ script is used for assembling, compiling and linking. The script is located at the root of the repository.

### Syntax

`build.py <target> [<more targets>...]`

A list of targets is shown if no arguments are passed to the script. If more than one target is specified, they are executed in order.

### Targets

- `assemble` - Assembles all `.asm` files in `asm_dir` (default `kernel/asm`), leaving object files in `obj_dir` (default `obj`)
- `libc` - Compiles all `.c` files in `libc_dir` (default `libc`), leaving object files in `obj_dir` (default `obj`)
- `kernel` - Compiles all `.c` files in `kernel_dir` (default `kernel_dir`), leaving object files in `obj_dir` (default `obj`)
- `link` - Links all `.o` files in `obj_dir` (default `obj`) using `linker_script` (default `linker.ld`), leaving BIN file in `build_dir` (default `build`)
- `initrd` - Creates the initrd tarball from files in `initrd_dir` (default `initrd`), leaving it in `iso_dir` (default `iso`)
- `iso` - Creates an ISO file using `bin_file` (default `build/tsukios.bin`), leaving it in `build_dir` (default `build`)
- `all` - Executes `assemble`, `libc`, `kernel`, `link` and `iso` in order
- `clean` - Deletes BIN and ISO files and every object file
- `disk` - Creates/formats a QCOW2 1GB disk at `disk_file` (default `build/disk.img`)
- `qemu` - Executes `disk` if `disk_file` doesn't exist and starts a i386 QEMU VM using the ISO file

### Constants

At the top of the build script, there are multiple constants specifying what programs, flags and directories to use for the build process. These can't be modified at runtime, they must be changed directly by the source code. For example, to use NASM instead of YASM change:

```py
assembler = "yasm"
assembler_flags = "-felf32"
```

to


```py
assembler = "nasm"
assembler_flags = "-felf32"
```

### Adding new targets

Adding new targets to the build script is simple. Write a function that executes the necessary steps (using the `run` function for shell commands), add constants if needed, then add it to `target_map`, like this:

```py
my_target_file = "my_target.txt"

...

def my_target():
    run(f"rm {my_target_file}", can_fail=True)
    run(f"cat 'test' >> {my_target_file}")

...

target_map = {
    ...
    "mytarget": my_target,
}
```