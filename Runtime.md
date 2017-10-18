* alloc.c - Allocation functions, including object constructors
* arm32le.c - Code specific to ARM32
* expeditor.c
* externs.h - Declarations (prototypes) for exported functions from most C files
* fasl.c - Format for saving compiled code?
* flushcache.c - Flushing of instruction cache?
* foreign.c - FFI
* gc.c
* globals.h - Global variables, in two groups: those that don't and those that do need to be preserved in a saved heap
* i3le.c - Seems to be shared between x86 and x86-64
* intern.c - Symbol interning and hash tables
* io.c - File paths, stat, directory listing
* itest.c
* [[main.c]] - The main Chez Scheme executable, initializes Scheme system, processes options, executes Scheme
* new-io.c - Compressed files and other IO functions
* number.c - Integers, bignums, floating point
* ppc32.c
* ppc32le.c
* [[prim5.c]] - RNG, file ops (chdir, mkdir, paths, fds, etc), sleep, processes
* [[prim.c]] - Primitive operations
* print.c - Object printing
* [[scheme.h]] - Defines data representation constants and macros/functions. Platform dependent.
* [[scheme.c]] - Scheme system, boot files
* schlib.c - Scheme system API functions? (make_string, make_vector, calling into scheme, etc)
* schsig.c - Continuations (single & multishot), errors & exits, interrupts, other signals
* segment.h - Memory segment related definitions
* segment.c - Memory segments
* sort.h - Macro to generate mergesort functions
* statics.c - Apparently exists as a declaration point for stuff declared as `extern` elsewhere
* stats.c - Mostly time and date functions
* symbol.c
* thread.h
* thread.c
* types.h - C types, size macros, memory stuff related to types
* windows.c
