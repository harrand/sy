# Low-level
The language does not intend to insulate you from how your machine actually works, even if doing so could in theory improve optimisations. See examples below:
- Memory is memory; you are free to type-pun and cast pointers freely to your hearts content.
- The rules of the language do not bind you to the whims of a non-existent abstract machine.
	- For example, to find out what happens if you do a signed-overflow, you consule your architecture/CPU manual for this, not language prose.
- Inline assembly is a first-class feature of the language, and you are encouraged to write your own code whenever needed.

# Autarkic Programming
In economics, *autarky* is the characteristic of self-sufficiency; to lack an external dependency to succeed. Sy intends to encourage *autarky* in programming - by lacking any inherent ability to link against anything. How much of libc do you *really* need?

As a result, Sy programs default to being very small, lightning-fast to compile, and userland-agnostic; you can generate a one-true "linux build" that will run on any platform that uses the linux kernel. You also don't need to compel your users to install a growing laundry-list of dependencies just to run your code.

- Sy programs cannot undergo static or dynamic linkage at compile-time. The only code available to a Sy program is all the code compiled by the compiler, or mapped automatically into the address space by the host kernel.
- Sy compilers may only produce executables. It cannot produce a relocatable object, nor a static or dynamic library.
- Batteries not included. There is no runtime at all - your entrypoint is truly the programs entrypoint.

# Anatomy of a Sy Program

From the perspective of the compiler, a Sy program is simply the summation of all of the defined types, functions, assemblies and build regions defined in the source code. You don't need to think about translation units, or header files, or modules, or whatever other monstrous constructs other languages keep making up.

To produce a Sy program, you need at least one build file. This is a source file (ending in .sy) that contains both the programs source code and the compiler instructions needed to build the final program.

Ready to write your first program? Read [the setup page]({% link setup.md %}) or go straight to [the learning page]({% link learn.md %}).
