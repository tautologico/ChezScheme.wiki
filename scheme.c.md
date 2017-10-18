### `Sscheme_init`

* Initializes the abnormal exit procedure
* Initializes the page size
* Calls `idiot_checks()`
* Verifies if the system state is not initialized
* Sets the state to `BOOTING`
* Sets `boot_count` to 0
* Initializes the `Sschemeheapdirs`
* Do some thread initialization (if compiled with thread support)
* (If compiled with `ITEST`, calls `bignum_test`)

### `idiot_checks`

Does many simple consistency checks, like verifying that the sizes of `ptr`,
`iptr` and `uptr` are all the same.

### `Sbuild_heap`

* Check that the current state is `BOOTING`
* Then change the state to `RUNNING`
* If no previous boot file has been specified (`boot_count == 0`), call `find_boot` to find a boot file with the same name as the executable name + extension `.boot`. Note that `find_boot` will increase `boot_count` if successful
* If there are boot files to load (`boot_count != 0`):
  * call `main_init` and `custom_init`
  * Initialize the thread context (there's a TC even if multiple threads disabled)
  * Some stuff about traps/interrupts
  * load all the boot files calling `load` (the first one marked as `base`)
* Call `Scompact_heap` if boot files were loaded (`boot_count != 0`)
* Call the Scheme function `$scheme_init` to complete the initialization on the Scheme side (using `boot_call`)

### `main_init`

* Get the current thread context `tc`
* Sets the allocation pointers to null:
```
/* force thread inline allocation to go through find_room until ready */
  AP(tc) = (ptr)0;
  EAP(tc) = (ptr)0;
  REAL_EAP(tc) = (ptr)0;
```
* Set up dummy CP so locking in read/write/Scall won't choke
* If first booting (`S_boot_time`), clear `S_G.protect_next`
* Initialize subsystems:
```
    S_segment_init();
    S_alloc_init();
    S_thread_init();
    S_intern_init();
    S_gc_init();
    S_number_init();
    S_schsig_init();
    S_new_io_init();
    S_print_init();
    S_stats_init();
    S_foreign_init();
    S_prim_init();
    S_prim5_init();
    S_fasl_init();
    S_machine_init();
    S_flushcache_init(); /* must come after S_machine_init(); */
#ifdef FEATURE_EXPEDITOR
    S_expeditor_init();
#endif /* FEATURE_EXPEDITOR */
```
* At this point, return if not `S_boot_time`
* Else, initialize some parts of the thread context:
  * `FXLENGTHBV`
  * `FXFIRSTBITSETBV`
  * `NULLIMMUTABLEVECTOR`, `NULLIMMUTABLEFXVECTOR`, `NULLIMMUTABLEBYTEVECTOR` & `NULLIMMUTABLESTRING`
  * `PARAMETERS`, `VIRTREG` virtual registers
  * variables related to `CODE` and `RPHEADER`
* initialize Scheme variables `$active-threads` and `$heap-reserve-ratio`

### `find_boot`

* Try to find a bootfile with the specified name, or search one in `SCHEMEHEAPDIRS`
* Open the bootfile as a compressed (zlib) file
* Check magic number, version and machine type in the bootfile
* Call `find_boot` recursively if the bootfile depends on another bootfile
* Fill in the values of the `boot_desc` struct with file handle and path of the bootfile for current `boot_count`
* Increments `boot_count`

### `load`

* All objects in the bootfile are loaded using `S_boot_read`
* If this is the base bootfile, try to load `error_invoke_code_object`, `invoke_code_object` and `base_rtd`
* Skip `LOADSKIP`+1 items (`LOADSKIP` is defined as 0)
* Then load each object from the bootfile in a loop:
  * if the object is a procedure, call it (`S_initframe` then `boot_call`)
  * if the next object is a pair, call `handle_visit_revisit`
  * it it's a vector, look at every element and
    * if the element is a pair, call `handle_visit_revisit`
    * if the element is a procedure, call it and use the result to initialize something in the vector
```
    S_initframe(tc, 0);
    INITVECTIT(x, j) = boot_call(tc, y, 0);
```

* `loadecho` controls if the objects are printed during the load process

### `boot_call`

* Set AC1 in the tc to the ptr to the procedure
* Set CP in the tc to `Svoid` (there is no caller code object)
* Set AC0 to the parameter `n` (number of arguments)
* Call `S_call_help` (in [[schlib.c]])
* Call `check_ap`
* Depending on the value of AC1 on exit:  (AC1 holds the number of returned vals)
  * if AC1 == 1, return the value of AC0 (return value of procedure)
  * if AC1 == 0, return `Svoid`
  * otherwise, return the value returned by `S_get_scheme_arg(tc, 0)`

### `check_ap`

Check the alignment of the AP.

### `Sscheme_script`

Call `run_script` passing parameter `programp` as 0.

### `Sscheme_program`

Call `run_script` passing parameter `programp` as 1.

### `run_script`

* Get the thread context `tc`
* Ensure the current state is `RUNNING`
* Build a (Scheme) list with the command line arguments, `arglist`
* Get the value of Scheme symbol `$script` and ensure it's a procedure
* Init a call frame (`S_initframe`), configure 3 arguments with `S_put_arg`:
  * the variable `programp`
  * the name of the script file (as a string)
  * the `arglist`
* then call `$script` using `boot_call`
* if the call returned an integer value, return this value
* otherwise, if the call returned `Svoid`, return 0, else 1

### `Sscheme_start`

* Get the thread context `tc`
* Ensure the current state is `RUNNING`
* Build a (Scheme) list with the command line arguments, `arglist`
* Get the value of Scheme symbol `$scheme` and ensure it's a procedure
* Init a call frame (`S_initframe`), configure 1 argument with `S_put_arg`:
  * the `arglist`
* then call `$scheme` using `boot_call`
* if the call returned an integer value, return this value
* otherwise, if the call returned `Svoid`, return 0, else 1

`$scheme` is probably the REPL on the Scheme side.

### `Sscheme_deinit`

* Get the thread context `tc`
* Ensure the state is `RUNNING`
* Get the value of Scheme symbol `$close-files`
* Call `$close-files` via `boot_call` (with `S_initframe`)
* Change state to `DEINITIALIZED`
