This file contains constructor functions for most basic objects
(exceptions include `Scons` which is in [[alloc.c]]). Also converters
from symbol to string and vice-versa, and function calling helpers.

Functions to obtain and set the top level value of a Scheme symbol.

### `Sstring_to_symbol`

Calls `S_intern` passing the string to intern.

### `Stop_level_value`

* Change `DISABLECOUNT` before and after the main call
* Call the Scheme function `$c-tlv` passing the symbol to lookup

### `Sset_top_level_value`

* Change `DISABLECOUNT` before and after the main call
* Call Scheme function `$c-stlv!` passing the symbol and new value

### `Sinitframe`

Obtain the thread context `tc` and call `S_initframe`

### `S_initframe`

```
void S_initframe(tc, n) ptr tc; iptr n; {
  /* check for and handle stack overflow */
    if ((ptr *)SFP(tc) + n + 2 > (ptr *)ESP(tc))
        S_overflow(tc, (n+2)*sizeof(ptr));

  /* intermediate frame contains old RA + cchain */;
    SFP(tc) = (ptr)((ptr *)SFP(tc) + 2);
}
```

### `Sput_arg`

Obtain the thread context `tc` and call `S_put_arg`

### `S_put_arg`

If the argument fits in a register, store it as `REGARG` in the `tc`,
otherwise put it in the `FRAME`.

These definitions in [[types.h]]:

```
#define REGARG(tc,i) ARGREG(tc,(i)-1)
#define FRAME(tc,i) (((ptr *)SFP(tc))[i])
```

While `ARGREG` is defined in the platform-specific file [[equates.h]]:

```
#define ARGREG(x,i) (((void* *)((uptr)(x)+0))[i])
```

Where `x` is a thread context.

A `FRAME` argument seems to be stored in the stack, according to the
pointer `SFP` stored in the thread context. The "register" arguments
are stored in the thread context itself, but maybe they are copied to
registers later?

### `Scall`

Obtain the thread context `tc` and call `S_call`

### `S_call`

* Set AC0 to the number of arguments
* Set AC1 to the closure to call
* Call `S_call_help`

### `S_call_help`

* lock the caller's code object (if present at CP)
* Change CP to the closure to call (stored in AC1)
* Create a jump buffer `jb = CREATEJMPBUF()`
* Do a setjmp and call `S_generic_invoke(tc, S_G.invoke_code_object)` on first return
* On normal return from called procedure, update `CCHAIN`
* Check if a single value was returned in a single value context
* Restore the caller code object

### `S_call_` helpers

Get the thread context,
call the closure in AC1 (by calling `S_call_help`) and
return the value in AC0 converting it to the appropriate type
according to the function name, for example `S_call_int32`.

### `S_return`

* Get the thread context `tc`
* Change `SFP` (whatever that means)
* verify saved cchain is sublist of current cchain
* error checks are done; now unlock affected code objects
* reset cchain and return via longjmp

Note that `S_return` is installed as a primitive in [[prim.c]] as
`CENTRY_Sreturn`, and is not called elsewhere in the C code.
