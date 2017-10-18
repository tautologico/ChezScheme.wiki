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
