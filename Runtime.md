* alloc.c - Allocation functions, including object constructors
* arm32le.c - Code specific to ARM32
* expeditor.c
* fasl.c - Format for saving compiled code?
* flushcache.c - Flushing of instruction cache?
* foreign.c - FFI
* gc.c
* i3le.c - Seems to be shared between x86 and x86-64
* intern.c - Symbol interning and hash tables
* io.c - File paths, stat, directory listing
* itest.c
* main.c - The main Chez Scheme executable, initializes Scheme system, processes options, executes Scheme
* new-io.c - Compressed files and other IO functions
* number.c - Integers, bignums, floating point
* ppc32.c
* ppc32le.c
* prim5.c - RNG, file ops (chdir, mkdir, paths, fds, etc), sleep, processes
* prim.c - Primitive operations
* print.c - Object printing
* [[scheme.h]] - Defines data representation constants and macros/functions. Platform dependent. 
* scheme.c - Scheme system, boot files
* schlib.c - Scheme system API functions? (make_string, make_vector, calling into scheme, etc)
* schsig.c - Continuations (single & multishot), errors & exits, interrupts, other signals
* segment.c
* statics.c
* stats.c
* symbol.c
* thread.c
* windows.c
