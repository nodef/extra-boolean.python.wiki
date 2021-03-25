Checks if antecedent ⇎ consequent (a ⇎ b).
[:newspaper:](https://python3f.github.io/extra-boolean/neq)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/neq)

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```python
neq(a, b)
# a: antecedent
# b: consequent
```

```python
from extra_boolean import neq


neq(True, False)
# True

neq(False, True)
# True

neq(True, True)
# False

neq(False, False)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional](https://en.wikipedia.org/wiki/Logical_biconditional)
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[imply]: https://github.com/python3f/extra-boolean/wiki/imply
[eq]: https://github.com/python3f/extra-boolean/wiki/eq
[neq]: https://github.com/python3f/extra-boolean/wiki/neq
