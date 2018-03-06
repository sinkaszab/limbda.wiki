# Functions

## reduce

`reduce` needs a reducer fn which needs to accept 2 arguments. First arg is the accumulator which you should return if you wish to successfully reduce a collection. Second arg will be a so called `pair`--that is a key-value pair of type `Array`. If the reduced collection is itself an `Array`, the key will be the index value. Object & Map will put their key in there. `reduce` implements a standard behaviour, you can transform any built-in JS collection type: Array, Object, Map, Set, Arguments, NodeList, etc. ...

```javascript
reduce(reducerFunction: Function, collection: AnyColl, initialValue: Any?) -> Any?
```

### reducerFunction

```javascript
function (accumulator: Any, pair: Array) -> accumulatedValue
```

### Example

```javascript
const coll = new Map([['a', 1], ['b', 2], ['c', 3]]);

const reducer = (a, [k, v]) => a + v;

const sum = reduce(reducer, coll, 0);
// => 6
```

## map

`map` accepts 2 arguments. The first argument is a transformation function. The second argument is a collection of any type. Currently only 1 collection is accepted. The transformation function should return the transformed value or a `pair` as a new collection will be built. If no return value given, the element will be of type `undefined`. The transformation function has to accept a `pair`, an `Array` of 2 elements: key, value. Arrays & like will give their index as key, Object, Map, etc., give their defined keys. The result of a `map` transformation will be an `Array` with the returned values of the transformation function.

```javascript
map(transformationFunction: Function, collection: AnyColl) -> Array<Item|Pair?>
```

### transformationFunction

If you'd like an `Array` back, return the transformed value. Else its best to return a `pair`. (This will be future proof for the planned future transformation functions. Anyway you can pipe this way map to filter, etc..)

```javascript
function (pair: Array) -> Array<Any?>
```

### Example

```javascript
const transformationFunction = ([k, v]) => [k, ++v];

const incremented = map(transformationFunction, {a: 1, b: 2, c: 3});
// => [ [ 'a', 2 ], [ 'b', 3 ], [ 'c', 4 ] ]
```

## filter

`filter` accepts 2 arguments. A comparator function at the first place that needs to accept a `pair`--key-value type of `Array` and a collection as its second argument which can be any JS built-in collection. `filter` will return an `Array` of key-value pairs.

```javascript
filter(comparatorFunction: Function, collection: AnyColl) -> Array<Pair?>
```

### comparatorFunction

You can return any value from your comparator function, but you should consider it will coerce to a `Boolean` value. The interface of the comparator function doesn't force you to return `Boolean`, but it's highly advised to not return any funky Object that would coerce to unwanted value.

```javascript
function (pair: Array) -> Any?
```

### Example

```javascript
const comparator = ([k, v]) => v > 3 ? v : null;

const filtered = filter(comparator, [1, 2, 3, 4, 5, 6]);
// => [ [ 3, 4 ], [ 4, 5 ], [ 5, 6 ] ]
```
