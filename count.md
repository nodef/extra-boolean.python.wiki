Counts no. of true values.
[:newspaper:](https://python3f.github.io/extra-boolean/count)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/count)

> Can be used to implement one-hot / one-cold detector.

<br>

```python
count(a, b, ...)
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import count


count(True, True)
# 2

count(True, False)
# 1

count(True, True, True, False)
# 3           ^     ^     ^

count(False, True, False, False)
# 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)
