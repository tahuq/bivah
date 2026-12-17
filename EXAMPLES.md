# bivah examples

Worked examples for bivah: each one shows a small input with a link guard problem and the exact report it produces.

## Example 1

```
$ bivah sample1.txt
bivah: page 1: warn (link guard)
```

Exit status: 1.

## Example 2

```
$ bivah sample2.txt
bivah: page 2: ok (link guard)
```

Exit status: 0.

## Example 3

```
$ bivah sample3.txt
bivah: page 3: fix (link guard)
```

Exit status: 1.

