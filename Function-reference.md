## Binder

### Variables

Public variables of a Binder instance.

| Variable | Type | Readonly | Description |
|----------|------|----------|-------------|
| data | Array | True | The array containing the source data |
| map_fn | Function | True | Callback function passed on creation (see constructor) |
| index | Array | True | Sorted index of references (array indexes) to the source data |
| size | Integer | True | Size of the index |

### Constructor
**(data, map_fn, [build])**

Creates a new binder for the provided array.

| Argument | Type | Description |
|----------|------|-------------|
| data | Array | The array containing the source data |
| map_fn | Function | Callback function that takes an item from your array and returns the value to index / sort by |
| [build] | Boolean | Whether to build the sorted index at creation (true) or not (false). **Default:** false |

**Returns:** Binder

**Example:**

```gml
dictionary = [
    {word: "binary", score: 4},
    {word: "search", score: 7},
]

// Creates a binder with the dictionary entries sorted (and searchable) by word
word_binder = new Binder(dictionary, function(_entry) { return _entry.word; });

// Creates a binder with the dictionary entries sorted (and searchable) by word
score_binder = new Binder(items, function(_entry) { return _entry.score; });
```

---

### .build_index
()

Generates (or re-generates) the sorted index of your data for this binder.

**Returns:** N/A

**Example:**

```gml
word_binder = new Binder(dictionary, function(_entry) { return _entry.word; });
word_binder.build_index();
```

### .from_json
**(json_string)**

Loads the binder index from a pre-built index stored as JSON string (using to_json()).
Returns true if successful, false otherwise.

| Argument | Type | Description |
|----------|------|-------------|
| json_string | String | JSON data as string |

**Returns:** Boolean

**Example:**

```gml
// Creates a binder indexed by word, and builds the index from a previously stored json string.

word_binder = new Binder(dictionary, function(_entry) { return _entry.word; });
word_binder.from_json(json);
```

### .get_ref
**(pos)**

Returns the reference (array position) to the source data at position _pos_ of the index.

| Argument | Type | Description |
|----------|------|-------------|
| pos | Real | Position in the binder index |

**Returns:** Real

**Example:**

```gml
// Gets the first dictionary entry in the Binder, and retrieves its value in the dictionary.

var _i = word_binder.get_ref(0);
var _first_entry = dictionary[_i];
```

### .get_val
**(pos)**

Gets the reference at position _pos_ in the binder index, and returns its value from the source data, as mapped by the binder map_fn function. In short, gets the corresponding value, and returns the result of map_fn(value).

| Argument | Type | Description |
|----------|------|-------------|
| pos | Real | Position in the binder index |

**Returns:** Any

**Example:**

```gml
// Gets the first entry in the Binder, and retrieves its (mapped) value in the source data.

var _word = word_binder.get_val(0);
```

### .get_val_raw
**(pos)**

Gets the reference at position _pos_ in the binder index, and returns its raw (unmodified by map_fn) value from the source data.

| Argument | Type | Description |
|----------|------|-------------|
| pos | Real | Position in the binder index |

**Returns:** Any

**Example:**

```gml
// Gets the first dictionary entry in the Binder, and retrieves its raw value in the dictionary.

var _entry = word_binder.get_val_raw(0);
```

### .load
**(filename)**

Synchronously load a binder index (as stored by save()) from the specified file. Returns whether the loading was successful.

Please consider that on console platforms synchronous saving and loading should not be used. Instead, you should provide your own async load by using the result of to_json() and from_json().

| Argument | Type | Description |
|----------|------|-------------|
| filename | String | Name and path of the file to load, incl. extension |

**Returns:** Boolean

**Example:**

```gml
// Tries to load a bindex index from file
word_binder = new Binder(dictionary, function(_entry) { return _entry.word; });
var _success = word_binder.load("words_binder.json");

// If unsuccessful, build the index from scratch and store it for reload
if(!_success) {
    word_binder.build();
    word_binder.save("words_binder.json");
}
```

## BinderResult

## Helpers