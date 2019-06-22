### What is MPIR?

[MPIR](http://mpir.org) is an open source cross-platform multi-precision integer/rational/float numbers library forked from and interface-compatible with [GMP](https://gmplib.org/).  It lets you create, manipulate, and perform math on numbers as large as your RAM permits.  It works on a variety on platforms and is performance-tuned for many different processors.  MPIR is written in C/C++ and assembler, and has many contributors.

### What is MPIR.Net?

MPIR.Net is a .Net wrapper for MPIR, written by me, Alex Dyachenko, in C++/CLI, and exposes managed .Net classes that can be consumed in any .Net language, and call directly into MPIR routines for maximum performance.  Because MPIR includes processor-specific, optimized builds, and MPIR.Net is a minimally thin wrapper, in most applications you will end up running very close to 100% native, assembly-optimized code.  MPIR.Net's interface, however, is fully object-oriented and intuitive for any managed developer, with just a handful of idiomatic patterns that are easy to learn and allow to write clean, robust code.

Currently, MPIR.Net runs on Windows and requires a recent version of Microsoft Visual Studio (version 2012 or later, Community Edition or better) to build.  I'd like to figure out a way for it to be used from .Net on Linux, but due to lack of experience with that environment I have not looked into the subject as yet.

### How do I get started using MPIR.Net?

[MPIR](http://mpir.org) is a developer tool, and is distributed as [source code](http://mpir.org/#release), from which you can build it for your specific processor and OS.  Because MPIR.Net depends directly on MPIR, it too is distributed as source.  MPIR.Net was originally forked from [MPIR](https://github.com/wbhart/mpir), and was later merged into MPIR's official GitHub repository.  Later, the Windows builds were restructured and it became necessary to re-fork MPIR.Net from [Brian Gladman's Windows fork](https://github.com/BrianGladman/mpir).  Therefore, you can obtain MPIR.Net source code by cloning either this forked [repository](https://github.com/adyache/mpir), its [parent](https://github.com/BrianGladman/mpir) maintained by Brian Gladman, or the [master MPIR repository](https://github.com/wbhart/mpir) on GitHub.  You'll get the same code, give or take any outstanding pull requests.  This repository includes both MPIR and MPIR.Net.  Instructions for building MPIR.Net from sources are [here](Building-MPIR.Net).
