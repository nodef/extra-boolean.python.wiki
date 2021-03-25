Checks if any value is False.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```python
nand([a], [b], [c], [d], [e], [f], [g], [h])
# a: 1st boolean
# b: 2nd boolean
# c: 3rd boolean
# d: 4th boolean
# e: 5th boolean
# f: 6th boolean
# g: 7th boolean
# h: 8th boolean
```

```python
const {nand} = require("extra-boolean");

nand(True, False);
# True

nand(True, True);
# False

nand(True, True, False, True);
# True

nand(True, True, True, True);
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[and]: https://github.com/python3f/extra-boolean/wiki/and_
[nand]: https://github.com/python3f/extra-boolean/wiki/nand
[or]: https://github.com/python3f/extra-boolean/wiki/or_
[not]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
