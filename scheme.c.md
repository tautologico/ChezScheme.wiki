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
