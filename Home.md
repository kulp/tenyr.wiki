tenyr aspires to be a complete 32-bit computing environment (simulated architecture, operating system, compiler, utilities). It is very much a work in progress. A preliminary [[assembler]] / disassembler (tas) and [[simulator]] (tsim) exist, and the [toycen](https://github.com/kulp/toycen) compiler project will probably supply the compiler component when it can generate code at all.

Binaries for some architectures are generated nightly from the master branch and [can be downloaded here](http://kulp.ch/tenyr/bin/).

The tenyr architecture and its simulator have the following features (which may be construed as bugs) :

* two's complement
    * true = -1, false = 0
* 32-bit only
* 16 mostly-general-purpose registers named A - P
    * register A is always zero
    * register P is IP (instruction pointer)
        * can be read and written directly
        * points to next instruction
* no hardware stack support
* no hardware floating-point whatsoever
* no integer divide
* fixed-width, 32-bit instructions
* as few ways to do something as reasonably possible
* single-core (no SMP, no NUMA, no hardware threads, no multicore)
* word-addressed (no endianness)
* all CPU configuration registers are memory-mapped