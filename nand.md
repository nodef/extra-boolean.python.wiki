Checks if any value is false.
[:newspaper:](https://python3f.github.io/extra-boolean/nand)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/nand)

> Similar: [and_], [nand].<br>
> Similar: [and_], [or_], [not_], [xor].

<br>

```python
nand(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import nand


nand(True, False)
# True

nand(True, True)
# False

nand(True, True, False, True)
# True

nand(True, True, True, True)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[and_]: https://github.com/python3f/extra-boolean/wiki/and_
[nand]: https://github.com/python3f/extra-boolean/wiki/nand
[or_]: https://github.com/python3f/extra-boolean/wiki/or_
[not_]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
