Checks if ith value is True.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

<br>

```python
select(i, [a], [b], [c], [d], [e], [f], [g], [h])
# i: index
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
const {select} = require("extra-boolean");

select(0, True, False);
# True            ^

select(1, True, False);
# False                  ^

select(1, True, True, False, False);
# True                  ^

select(2, True, True, False, False);
# False                        ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)
