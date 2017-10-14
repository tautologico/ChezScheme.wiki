## scheme.h

All Scheme objects are of type `ptr`. Types `iptr` and `uptr` 
are signed and unsigned ints of the same size as a `ptr`. On 
a 64-bit system, these are all 64 bits. 

Code snippets below are from a6osx (64-bit) and i3osx (32-bit),
but are identical to the ones in a6le and i3le. 

### Data representation

The lowest three bits are used for a tag (see the paper "Don't Stop the BIBOP"). 
Some values are stored unboxed, directly in the `ptr`. 

#### Primary tags

Fixnums have tag 0 and value in the higher bits. On 64-bit systems, 61 bits are 
used to store the value: 
```
#define Sfixnump(x) (((uptr)(x)&0x7)==0x0)
#define Sfixnum_value(x) ((iptr)(x)/8)
```
On a 32-bit system only two bits are used for the tag, leaving 30 bits to 
store the value:
```
#define Sfixnump(x) (((uptr)(x)&0x3)==0x0)
#define Sfixnum_value(x) ((iptr)(x)/4)
```

A pair has tag equal to 1. The car pointer is at an offset of 7 from the base pointer, 
and the cdr is at offset 15 (for 64-bit systems) or 11 (32-bit). 
```
#define Spairp(x) (((uptr)(x)&0x7)==0x1)
#define Scar(x) (*((ptr *)((uptr)(x)+7)))
#define Scdr(x) (*((ptr *)((uptr)(x)+15)))
```

flonums have tag 2. The value is accessed at offset 6 from base pointer. 
```
#define Sflonump(x) (((uptr)(x)&0x7)==0x2)
#define Sflonum_value(x) (*((double *)((uptr)(x)+6)))
```

Symbols have tag 3. 
```
#define Ssymbolp(x) (((uptr)(x)&0x7)==0x3)
```

Apparently the tag value 4 is not used. Note that since fixnums occupy 30 bits in 32-bit platforms (using the 
highest bit reserved for a tag to store the lowest bit of the value), a fixnum with odd value will have a "tag" equal to 4. So the 
tag value 4 may be avoided because of this. 

Procedures have tag 5.
```
#define Sprocedurep(x) (((uptr)(x)&0x7)==0x5)
```

Tag value 6 needs a secondary tag to differentiate between a char, `null`, EOF, BWP, or a boolean value.

Tag value 7 represents many object types, distinguished by a secondary tag: (standard) vectors, fixnum vectors, byte vectors, strings, bignums, boxes, inexactnums, exactnums, ratnums, input ports, output ports and records. 

#### Secondary tags

A char has the lowest 8 bits equal to `0x16`, and its value in the higher bits. 
```
#define Scharp(x) (((uptr)(x)&0xFF)==0x16)
#define Schar_value(x) ((string_char)((uptr)(x)>>8))
```
`string_char` is defined as a 32-bit value (even on 64-bit systems):
```
typedef unsigned int string_char;
```

Booleans have tag 6 and the higher 4 bits in the low byte equal to zero. The value is represented in 
bit 3: `false` has bit 3 cleared and `true` has it set.
```
#define Sbooleanp(x) (((uptr)(x)&0xF7)==0x6)
#define Strue ((ptr)0xE)
#define Sfalse ((ptr)0x6)
```

`nil` has tag 6 and high nibble equal to 2:
```
#define Snil ((ptr)0x26)
```

EOF has tag 6 and high nibble equal to 3:
```
#define Seof_object ((ptr)0x36)
```

BWP has value `0x4E` and void has value `0x3E` (both with tag 6):
```
#define Sbwp_object ((ptr)0x4E)
#define Svoid ((ptr)0x3E)
```
