Checks if any value is true.
[:newspaper:](https://python3f.github.io/extra-boolean/or_)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/or_)

> Similar: [or_], [nor].<br>
> Similar: [and_], [or_], [not_], [xor].

<br>

```python
or_(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import or_


or_(True, False)
# True

or_(False, False)
# False

or_(False, True, False, True)
# True

or_(False, False, False, False)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/or__gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[or_]: https://github.com/python3f/extra-boolean/wiki/or_
[nor]: https://github.com/python3f/extra-boolean/wiki/nor
[and_]: https://github.com/python3f/extra-boolean/wiki/and_
[not_]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
