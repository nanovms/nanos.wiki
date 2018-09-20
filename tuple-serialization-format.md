# tuples

tuples represent metadata in uniboot. a tuple is a map from utf8 strings (buffers) to a union type
of 

in the runtime, each tuple value is associated with a dynamic runtime type (not entirely
true, buffer values aren't tagged, which we should fix)

# serialization

tuple serialization is used to append data into the filesystem log, and eventually as
a distributed monitoring and control protocol.

## variable length integers
 
## headers

| 7  | 6 | 5  | 4 | 3  | 2 | 1  | 0 |
| -- | -- | -- | -- | -- | -- | -- | -- | 
| type  | reference  | length continuation | len4 | len3 | len2 | len1 | len0 |

| 7  | 6 | 5  | 4 | 3  | 2 | 1  | 0 |
| -- | -- | -- | -- | -- | -- | -- | -- | 
| length continuation | len6 | len5 | len4 | len3 |len2 |len1 |len0 |

## tuples 
  the serialization for tuples is:
    (T, r, Values) 
   for each value a key name (a buffer, immediate or reference), a value 
   which is either a tuple or a buffer

## buffers
   (B, r, [length of the strings]
    
## numbers
   numbers are currently encoded and decoded as base 10 utf8 strings. it may be more 
   convenient to encode them variable length integers
