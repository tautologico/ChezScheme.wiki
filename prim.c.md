
### `install_library_entry`

Parameters:
* `n` number of library entry
* `x` procedure or code object to install

* Check if `n` is a fixnum with valid value
* Chech that `x` is a procedure or code object
* Check that there is no entry already for index `n`
* change value of `S_G.library_entry_vector` at index `n` to `x`
* if `n` is the number of the "nonprocedure code", store `x`
  in `S_G.nonprocedure_code` and call `S_retrofit_nonprocedure_code`

`S_G.library_entry_vector` is a Scheme vector. 

### `S_lookup_library_entry`

* Check if `n` has a valid value
* Check if the library entry at index `n` is initialized
* Return the library entry at index `n`

### `scheme_install_library_entry()`

Install a library entry from the Scheme side?

### `create_library_entry_vector()`

Create a new vector (with `S_vector` constructor),
assign `S_G.library_entry_vector` to it and initialize
all entries with `Sfalse`.

### `install_c_entry`

Similar to `install_library_entry` but installing
an entry for `S_G.c_entry_vector`.

### `S_lookup_c_entry`

Similar to `S_lookup_library_entry` but searching
in `S_G.c_entry_vector`.

### `create_c_entry_vector`

Create a new vector, assign `S_G.c_entry_vector` to it,
initialize entries with `Sfalse`, then install
a bunch of entries including the following:

* `S_G.thread_context` as `CENTRY_thread_context`
* `s_get_thread_context` as `CENTRY_get_thread_context`
* `S_return` as `CENTRY_Sreturn`
* `scheme_install_library_entry` as `CENTRY_install_library_entry`
* `S_call_` helpers as `CENTRY_Scall_`
* At the end, check that all entries are initialized

### `S_prim_init`

* Create the library entry vector and C entry vector
* Call `Sforeign_symbol` (from [[foreign.c]]) for a bunch of symbols
