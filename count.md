Counts no. of true values.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

> Can be used to implement one-hot / one-cold detector.

<br>

```python
count([a], [b], [c], [d], [e], [f], [g], [h])
# a: 1st boolean
# b: 2nd boolean
# c: 3rd boolean
# d: 4th boolean
# e: 5th boolean
# f: 6th boolean
# g: 7th boolean
# h: 8th boolean
```

```python
const {count} = require("extra-boolean");

count(True, True);
# 2

count(True, False);
# 1

count(True, True, True, False);
# 3           ^     ^     ^

count(False, True, False, False);
# 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)
