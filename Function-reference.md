## Binder

### Constructor
#### new Binder(data, map_fn, [build])

Creates a new binder for the provided array.

| Argument | Type | Description |
|----------|------|-------------|
| data | Array | The array containing the source data |
| map_fn | Function | Callback function that takes an item from your array and returns the value to index / sort by |
| [build] | Boolean | Whether to build the sorted index at creation (true) or not (false). **Default:** false |

**Returns:** Binder

**Example:**

```gml
items = [
    {name: "Potion", value: 4},
    {name: "Sword", value: 7},
]

// Creates a binder with the items sorted (and searchable) by name
items_by_name = new Binder(items, function(_item) { return _item.name; });
```

### .build_index
#### .build_index()

Generates (or re-generates) the sorted index of your data for this binder.

**Returns:** N/A

**Example:**

```gml
items_by_name = new Binder(items, function(_item) { return _item.name; });
items_by_name.build_index();
```

## BinderResult

## Helpers