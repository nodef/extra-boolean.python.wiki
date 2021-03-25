Checks if all values are false.
[:newspaper:](https://python3f.github.io/extra-boolean/nor)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/nor)

> Similar: [or_], [nor].<br>
> Similar: [and_], [or_], [not_], [xor].

<br>

```python
nor(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import nor


nor(False, False)
# True

nor(True, False)
# False

nor(False, False, False, False)
# True

nor(False, False, True, False)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[or_]: https://github.com/python3f/extra-boolean/wiki/or_
[nor]: https://github.com/python3f/extra-boolean/wiki/nor
[and_]: https://github.com/python3f/extra-boolean/wiki/and_
[not_]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
