This is the entry point for the "default" Chez Scheme system, in the `main` function. 

### The `main` function

The outline of the `main` function is simple:
* Calls `Sscheme_init`
* Processes command-line options (a bit more than 56% of the code of the function is taken up with that)
* Calls `Sbuild_heap`
* If it was compiled with the option for a C REPL, it executes a simple REPL
* Otherwise, it calls a bunch of functions to activate/deactivate options, then either calls 
  * `Sscheme_script`,
  * `Sscheme_program` or
  * `Sscheme_start`
* At the end, there is code to save a heap (though this seems to be disabled)
* Finally, it calls `Sscheme_deinit`
* And calls `exit` passing as status the return value from one of the three functions above

All the `Sscheme` functions are defined in [[scheme.c]]. 