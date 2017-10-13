## scheme.h

All Scheme objects are of type `ptr`. Types `iptr` and `uptr` 
are signed and unsigned ints of the same size as a `ptr`. On 
a 64-bit system, these are all 64 bits. 

### Data representation

The lowest three bits are used for a tag (see the paper "Don't Stop the BIBOP"). 
Some values are stored unboxed, directly in the `ptr`. 

#### Primary objects

Fixnums have tag 0 and value in the higher bits (29 useful bits in 32-bit systems, 
61 useful bits in 64-bit systems). 
```
#define Sfixnump(x) (((uptr)(x)&0x7)==0x0)
#define Sfixnum_value(x) ((iptr)(x)/8)
```

A pair has tag equal to 1. 
```
#define Spairp(x) (((uptr)(x)&0x7)==0x1)
#define Scar(x) (*((ptr *)((uptr)(x)+7)))
#define Scdr(x) (*((ptr *)((uptr)(x)+15)))
```

#### Secondary objects

A char has the lowest 8 bits equal to `0x16`, and its value in the higher bits. 
```
#define Scharp(x) (((uptr)(x)&0xFF)==0x16)
#define Schar_value(x) ((string_char)((uptr)(x)>>8))
```