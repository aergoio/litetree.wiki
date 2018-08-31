### Informing the branch and/or commit:

```
PRAGMA set_meta {key} {value}
```

```
PRAGMA get_meta {key} [{format}]
```

Where `key` is `[{branch}][.][{commit}]`

Setting the value:

```
PRAGMA set_meta master {value}
PRAGMA set_meta master.5 {value}
PRAGMA set_meta 5 {value}
```

Getting the value:

```
PRAGMA get_meta master
PRAGMA get_meta master.5
PRAGMA get_meta 5
```

This implies that branch names cannot be numbers.

Or use quotes for branch names that are numbers:

```
PRAGMA get_meta '5'
PRAGMA get_meta '5'.3
```

The branch name must be verified / valid

The commit id/number as well


### The value can be formatted as:

Netstring (null characters can be in the buffer):
```
3:abc,
```

Using quotes:
```
""
```

In hex:
```
x'010203ABCDEF…'
```
or
```
hex:010203ABCDEF…
```

### Retrieving binary values

In Netstring format:

```
PRAGMA get_meta {key} netstring
```

In hex format:

```
PRAGMA get_meta {key} hex
```

### Optional / Experimental: use of pointers

The advantage of this is avoiding encoding and decoding the values

#### Setting the value:

```
PRAGMA set_meta {key} {ptr} {size}
```

eg:

```
PRAGMA set_meta master.5 0xdeadbeef 0x2a
```
and
```
PRAGMA set_meta master.5 3735928559 42
```
are equivalent.

#### Getting the value:

```
PRAGMA get_meta {key} pointer
```

Returns:

```
{ptr} {size}
```

eg:

```
PRAGMA get_meta master.5 pointer
```

Returns:

```
deadbeef 2a
```

As decimal:

```
PRAGMA get_meta master.5 pointer.dec
```

Returns:

```
3735928559 42
```
