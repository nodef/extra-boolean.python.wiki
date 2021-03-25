Checks if antecedent ⇒ consequent (a ⇒ b).
[:newspaper:](https://python3f.github.io/extra-boolean/imp)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/imp)

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```python
imp(a, b)
# a: antecedent
# b: consequent
```

```python
from extra_boolean import imp


imp(False, False)
# True

imp(False, True)
# True

imp(True, True)
# True

imp(True, False)
# False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[imply]: https://github.com/python3f/extra-boolean/wiki/imply
[nimply]: https://github.com/python3f/extra-boolean/wiki/nimply
[eq]: https://github.com/python3f/extra-boolean/wiki/eq
