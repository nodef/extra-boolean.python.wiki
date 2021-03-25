Checks if ith value is true.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

<br>

```javascript
select(i, [a], [b], [c], [d], [e], [f], [g], [h])
// i: index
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
const {select} = require("extra-boolean");

select(0, true, false);
// true            ^

select(1, true, false);
// false                  ^

select(1, true, true, false, false);
// true                  ^

select(2, true, true, false, false);
// false                        ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)
