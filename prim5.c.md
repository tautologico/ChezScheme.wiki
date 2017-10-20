### `S_prim5_init`

* Calls to `Sforeign_symbol` (from [[foreign.c]]) to install
  many `(cs)` primitives, including functionality related to
  * threads
  * the heap
  * weak pairs
  * code objects
  * relocation table
  * interning (`s_intern` and similar functions)
  * time functions
  * file I/O functions
  * low-level logical operations
  * mathematical functions (`exp`, trigonometric, etc)
