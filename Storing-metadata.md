## Storing metadata

### Informing the branch and/or commit:

```
PRAGMA set_meta key value
```

Where `key` is `<branch>.<commit>`

Setting the value:

```
PRAGMA set_meta master value
PRAGMA set_meta master.5 value
PRAGMA set_meta 5 value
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
PRAGMA get_meta ‘5’
PRAGMA get_meta ‘5’.3
```

The branch name must be verified / valid

The commit id/number as well


### Where the value can be formatted as:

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
0x010203ABCDEF…
```
