Sy is a low-level, statically-typed systems programming language. It is intended to act as a 'high-level assembly', similar to writing C on bare metal.

# Low-level

The language does not intend to insulate you from how your machine actually works, even if doing so could in theory "improve optimisations". See examples below:
- Memory is memory; you are free to type-pun and cast pointers freely to your hearts content.
- The concept of "undefined behaviour" does not exist in Sy. Limitations are well-defined by your CPU manual instead of language prose.
- The existence of "syntactic sugar" and so-called "zero-cost abstractions" are virtually non-existent in Sy, because it aims to be a high-level assembly.
- There is no runtime library, nor default entrypoint. You can write your own, [it's easy!]({% link cheatsheet.md %})
- Sy uses a custom, stable ABI across all platforms. SYSV/Win64 support (C abi) is available but you will have to opt into it on a type-by-type basis.
- The use of inline-assembly is not discouraged in Sy, and the syntax to do so is less-disgusting than other languages.

# Dependency-Free

Sy compilers do not have the ability to link to existing binaries (neither static nor dynamic). Only static, non-PIE executables are generated, and those executables directly contain 100% of the programs source code. As a consequence, the concept of a linker does not exist in Sy.

This may sound ultra-problematic, but the advantages are numerous:
- Compilation speeds are generally massively faster than other languages that generate half-baked relocatable objects and then call upon a linker to produce the final executable.
- By default, you can ship a single executable without compelling your users to install a single dependency. No more package managers! \o/
- Link-time-optimisation just happens during the rest of the optimisations, because the whole program is statically known.
- It is natural to produce "Linux builds" of Sy programs, which run on all distros because it doesn't depend on any particular userland code (e.g libc).
	- Other languages consider this a colossal headache and take fairly ridiculous measures to untangle their own userland mess (e.g AppImages).

# Anatomy of a Sy Program

From the perspective of the compiler, a Sy program is purely the summation of all of the defined types, functions, assemblies and build instructions defined in the source code, in no particular order.

- You can use any of the above constructs before defining them; there is no such thing as a pre-declaration.
- Sy is strongly-typed by default, but you can opt-into implicit conversions on a type-by-type basis, instead of globally enabling/disabling it.
- Sy programs lack a runtime library and an entrypoint; the code you write is immediately what runs when you run your executable.

To produce a Sy program, you need at least one build file. This is a source file (ending in .sy) that contains both the programs source code and the compiler instructions needed to build the final program.

Ready to write your first program? Read [the setup page]({% link setup.md %}) or go straight to [the learning page]({% link learn.md %}).
