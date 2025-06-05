## About

Binder is a binary search library for those who need quick, efficient lookups on large datasets in games where lookup performance matters and linear searches or simple hashmaps just won’t cut it.

## Important concepts

**Binary search** is a common algorithm for efficiently finding a value in a list by repeatedly halving the search area until the value is found. Its speed comes from operating in logarithmic time, so searches stay efficient as data grows.

This speed comes at a price: binary search works on the assumption that your data is sorted according to the type of lookup you are trying to perform (for example, alphabetically for a word or word prefix search). This implies three key considerations:

1. It is not applicable if your search criteria can not be reduced to some kind of ordering (like full text search)
2. It's best for static datasets, where data doesn't change over time or changes infrequently
3. Your either need to sort your data before a lookup, or keep a sorted copy

For point 3, **Binder** uses the latter approach (sorted copy), but optimizes it by keeping just references to your original data entries instead of duplicating them.

In Game Maker, this kind of algorithm applies to a lot of use cases, like word games with large list of words that need to be retrieved in different ways (prefixes, suffixes, anagrams, length, ...), or data-driven games like dealing with a lot of stats.

## Documentation

[Quick start guide](https://github.com/Homunculus84/Binder/wiki/Quick-start-guide)

[Function reference](https://github.com/Homunculus84/Binder/wiki/Function-reference)

## Support

Please write a [new issue](https://github.com/Homunculus84/Binder/issues) in case of problems, questions or suggestions.

## License

Released under the [MIT license](https://github.com/Homunculus84/Binder/blob/main/LICENSE). Can be used in personal and commercial projects. Credit not required but appreciated.