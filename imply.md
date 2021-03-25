Checks if antecedent ⇒ consequent (a ⇒ b).
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```python
imply(a, b)
# a: antecedent
# b: consequent
```

```python
const {imply} = require("extra-boolean");

imply(False, False);
# True

imply(False, True);
# True

imply(True, True);
# True

imply(True, False);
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
