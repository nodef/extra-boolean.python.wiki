Checks if ith value is true.
[:newspaper:](https://python3f.github.io/extra-boolean/select)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/select)

<br>

```python
select(i, a, b, ...)
# i: index
# a: 1st boolean
# b: 2nd boolean
```

```python
from extra_boolean import select


select(0, True, False)
# True            ^

select(1, True, False)
# False                  ^

select(1, True, True, False, False)
# True                  ^

select(2, True, True, False, False)
# False                        ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)
