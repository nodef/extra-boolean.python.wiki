Converts string to boolean.
[:newspaper:](https://python3f.github.io/extra-boolean/)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/)

<br>

```javascript
parse(s)
// s: a string
```

```javascript
const {parse} = require("extra-boolean");

parse("1");
parse("truthy");
parse("not off");
// true

parse("not true");
parse("inactive");
parse("disabled");
// false
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)
