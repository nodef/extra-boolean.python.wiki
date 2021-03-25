Checks if antecedent ⇎ consequent (a ⇎ b).
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```javascript
neq(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {neq} = require("extra-boolean");

neq(true, false)
// true

neq(false, true)
// true

neq(true, true)
// false

neq(false, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional](https://en.wikipedia.org/wiki/Logical_biconditional)
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq
[neq]: https://github.com/nodef/extra-boolean/wiki/neq
