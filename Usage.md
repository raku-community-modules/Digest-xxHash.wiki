# Usage

Calculate a 32 or 64 bit hash value. 32 bit is very portable and will
yield the same result on both 32 bit and 64 bit operating systems but
will have a much higher collision rate. 64 bit not as portable, but has
a much lower collision rate.

```perl6
use Digest::xxHash;
my $hash = xxHash('some string');
```

Provides three routines.

* `xxHash()`    - Use 64 bit if available, fall back to 32 bit if
                  not. Will return different values on different
                  architectures.
* `xxHash32()`  - Use 32 bit only. High collision rate. Works anywhere.
* `xxHash64()`  - Use 64 bit only. Much lower collision rate. Dies on
                  32 bit OS.

All three are called similarly and have the same candidates and
parameters.

## Candidates

### String

```perl6
xxHash( 'whatever', :enc('UTF-8'), :seed(0) );
```

- Required parameter: `Str 'whatever'`
- Optional named parameter: `Str :enc` - encoding of data, default
  'UTF-8', may also use 'ISO-8859-1'.
- Optional named parameter: `Int :seed` - seed value for hash, default
  `0`, must fit in bit size of xxHash bit type.

### File

```perl6
xxHash( :file('/path/to/fname.file'), :seed(0) );
```

- Required named parameter: `Str :file` - files are read in binary mode
  to avoid encoding issues.
- Optional named parameter: `Int :seed` - seed value for hash, default
  `0`, must fit in bit size of xxHash bit type.

### IO

```perl6
xxHash( '/path/to/fname.file'.IO, :seed(0) );
```

- Required parameter: `IO` - should not be open
- Optional named parameter: `Int :seed` - seed value for hash, default
  `0`, must fit in bit size of xxHash bit type.

### Buf

```perl6
xxHash( Buf[uint8].new(0x60), :seed(0) );
```

- Required parameter: `Buf[uint8]`
- Optional named parameter: `Int :seed` - seed value for hash, default
  `0`, must fit in bit size of xxHash bit type.
