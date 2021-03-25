Checks if odd no. of values are true.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
xor([a], [b], [c], [d], [e], [f], [g], [h])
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
const {xor} = require("extra-boolean");

xor(true, false);
// true

xor(true, true);
// false

xor(true, true, true, false);
// true

xor(true, true, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)

[xor]: https://github.com/python3f/extra-boolean/wiki/xor
[xnor]: https://github.com/python3f/extra-boolean/wiki/xnor
[and]: https://github.com/python3f/extra-boolean/wiki/and_
[or]: https://github.com/python3f/extra-boolean/wiki/or_
[not]: https://github.com/python3f/extra-boolean/wiki/not_
