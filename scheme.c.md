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
* If no previous boot file has been specified (`boot_count == 0`), call `find_boot` to find a boot file with the same name as the executable name. Note that `find_boot` will increase `boot_count` if successful
* If there are boot files to load (`boot_count != 0`):
  * call `main_init` and `custom_init`
  * Initialize the thread context (there's a TC even if multiple threads disabled)
  * Some stuff about traps/interrupts 
  * load all the boot files calling `load`
* Call `Scompact_heap` if boot files were loaded (`boot_count != 0`)
* Call the Scheme function `$scheme_init` to complete the initialization on the Scheme side (using `boot_call`)

