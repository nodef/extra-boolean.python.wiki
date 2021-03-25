Checks if any value is true.
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
or([a], [b], [c], [d], [e], [f], [g], [h])
// a: 1st boolean
// b: 2nd boolean
// c: 3rd boolean
// d: 4th boolean
// e: 5th boolean
// f: 6th boolean
// g: 7th boolean
// h: 8th boolean
```

```javascript
const {or} = require("extra-boolean");

or(true, false);
// true

or(false, false);
// false

or(false, true, false, true);
// true

or(false, false, false, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/OR_gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[or]: https://github.com/nodef/extra-boolean/wiki/or
[nor]: https://github.com/nodef/extra-boolean/wiki/nor
[and]: https://github.com/nodef/extra-boolean/wiki/and
[not]: https://github.com/nodef/extra-boolean/wiki/not
[xor]: https://github.com/nodef/extra-boolean/wiki/xor
