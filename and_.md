Checks if all values are true.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
and([a], [b], [c], [d], [e], [f], [g], [h])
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
const {and} = require("extra-boolean");

and(true, true);
// true

and(true, false);
// false

and(true, true, true, true);
// true

and(true, false, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [AND gate](https://en.wikipedia.org/wiki/and__gate)
- [Logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction)

[and]: https://github.com/python3f/extra-boolean/wiki/and_
[nand]: https://github.com/python3f/extra-boolean/wiki/nand
[or]: https://github.com/python3f/extra-boolean/wiki/or_
[not]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
