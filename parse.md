Converts string to boolean.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

<br>

```python
parse(s)
# s: a string
```

```python
const {parse} = require("extra-boolean");

parse("1");
parse("truthy");
parse("not off");
# True

parse("not True");
parse("inactive");
parse("disabled");
# False
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)
