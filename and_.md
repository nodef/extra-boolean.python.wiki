Checks if all values are true.
[:newspaper:](https://python3f.github.io/extra-boolean/and_)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/and_)

> Similar: [and_], [nand].<br>
> Similar: [and_], [or_], [not_], [xor].

<br>

```python
and_(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import and_


and_(True, True)
# True

and_(True, False)
# False

and_(True, True, True, True)
# True

and_(True, False, True, True)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [AND gate](https://en.wikipedia.org/wiki/and__gate)
- [Logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction)

[and_]: https://github.com/python3f/extra-boolean/wiki/and_
[nand]: https://github.com/python3f/extra-boolean/wiki/nand
[or_]: https://github.com/python3f/extra-boolean/wiki/or_
[not_]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
