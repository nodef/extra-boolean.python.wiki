Checks if antecedent ⇔ consequent (a ⇔ b).
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```python
eqv(a, b)
# a: antecedent
# b: consequent
```

```python
const {eqv} = require("extra-boolean");

eqv(False, False);
# True

eqv(True, True);
# True

eqv(False, True);
# False

eqv(True, False);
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
