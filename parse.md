Converts string to boolean.
[:newspaper:](https://python3f.github.io/extra-boolean/parse)
[:blue_book:](https://github.com/python3f/extra-boolean/wiki/parse)

<br>

```python
parse(s)
# s: a string
```

```python
from extra_boolean import parse


parse("1")
parse("truthy")
parse("Not Off")
parse("Not Inactive")
# True

parse("cold")
parse("inactive")
parse("Negative Yes")
parse("Negative Aye")
# False
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)
- [Case insensitive regular expression without re.compile?](https://stackoverflow.com/a/23613042/1413259)
- [How can I check if a string represents an int, without using try/except?](https://stackoverflow.com/a/1265709/1413259)
- [Common Opposites - Antonyms Vocabulary Word List](https://www.enchantedlearning.com/wordlist/opposites.shtml)
