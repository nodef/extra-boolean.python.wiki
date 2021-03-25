Checks if all values are false.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
nor([a], [b], [c], [d], [e], [f], [g], [h])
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
const {nor} = require("extra-boolean");

nor(false, false);
// true

nor(true, false);
// false

nor(false, false, false, false);
// true

nor(false, false, true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[or]: https://github.com/python3f/extra-boolean/wiki/or_
[nor]: https://github.com/python3f/extra-boolean/wiki/nor
[and]: https://github.com/python3f/extra-boolean/wiki/and_
[not]: https://github.com/python3f/extra-boolean/wiki/not_
[xor]: https://github.com/python3f/extra-boolean/wiki/xor
