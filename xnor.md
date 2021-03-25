Checks if even no. of values are true.
[:newspaper:](https://python3f.github.io/extra-boolean/xnor)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/xnor)

> Similar: [xor], [xnor].<br>
> Similar: [and_], [or_], [not_], [xor].

<br>

```python
xnor(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import xnor


xnor(True, True)
# True

xnor(False, True)
# False

xnor(True, True, False, False)
# True

xnor(True, True, True, False)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XNOR gate](https://en.wikipedia.org/wiki/XNOR_gate)

[xor]: https://github.com/python3f/extra-boolean/wiki/xor
[xnor]: https://github.com/python3f/extra-boolean/wiki/xnor
[and_]: https://github.com/python3f/extra-boolean/wiki/and_
[or_]: https://github.com/python3f/extra-boolean/wiki/or_
[not_]: https://github.com/python3f/extra-boolean/wiki/not_
