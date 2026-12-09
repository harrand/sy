# Setup

1. Download the compiler via a [Github Release](https://github.com/harrand/sy/releases/latest)
2. Future reading material will assume you have renamed the binary to `syc` and it is available via your shell environment's `PATH`.
4. You're done.

## First Program

To build a Sy program, the compiler needs a build file. A build file is simply a source file (ending in .sy) containing a build region.

All Sy programs must have an entrypoint - it contains the code which is executed when the final program is ran. Most languages contain some kind of runtime library, which will provide an entrypoint for you that jumps into your program, runs it, and then exits properly.

In Sy, you have to do this yourself. How exactly this achieved depends on your target platform and whether you need to access parameters/environment data. Below is an example for Linux platforms on x86-64:

```go
// contents of first.sy:

== default ==
{
};

linux_exit : asm(edi : s32 ->)
{
	mov rax, 60
	syscall
};

$entrypoint $bare
main : func(-> v0)
{
	linux_exit(0);
};
```

Compile the code via: `syc first.sy`

It should generate a `build/syout` executable. You should be able to run it with no errors or crashes. Let's walk through what the code is going.

### Default Build Region

The code at the top creates a build region called `default`. In this simple example, it doesn't contain any build instructions (but that doesn't mean you can omit it!)

### Inline Assembly

On Linux, to exit a program, you need to perform a [syscall](https://man7.org/linux/man-pages/man2/syscalls.2.html). The syscall numbers and their parameters follow a stable and well-documented ABI for your platform. You can find a [list of them here](https://www.chromium.org/chromium-os/developer-library/reference/linux-constants/syscalls/#x86_64-64-bit).

This inline-assembly has a name - `linux_exit` and within the implementation it performs the `exit` syscall, with an argument of `0`. In libc, this would be equivalent to calling `exit(0)`.

Inline-assemblies can have any name you want - and you call them just like you would call a function. The entrypoint calls into this assembly, meaning that when you run the program the syscall is immediately invoked. This causees the program to exit normally.

### Entrypoint Function

The function at the bottom of the code is called `main`. This is just by convention - the name `main` doesn't have any special meaning in Sy. However, the function has 2 function-level attributes specified: `$entrypoint` and `$bare`.

The `$entrypoint` attribute is essential - it tells the compiler that this function is the entrypoint of the program, meaning that when it is run the kernel immediately jumps to the code therein. You cannot build a Sy program without a function being marked as the `$entrypoint`.

### Further Analysis

You can ask the compiler to dump extra information during compilation. This could be for a myriad of reasons. As this is a low-level programming language, it is important that you be able to see the generated code.

This can easily be done: `syc first.sy --dump-asm`

This dumps the entire generated code for the whole program. At time of writing, this prints out the following:
```asm
.blkbegin _0   ;main
mov edi, imm32 0
mov rax, imm32 60
syscall
ret
```

You can also dump the code only for a specific function. For example, to dump the assembly of function `foo`:


```bash
syc first.sy --dump-asm=foo
```

## Moving On

Now that you've compiled and successfully run a basic intro program, it is time to actually [learn Sy]({% link learn.md %}).
