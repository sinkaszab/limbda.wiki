# Documentation

## reduce

`reduce` needs a reducer fn which needs to accept 2 arguments. First arg is the accumulator which you should return if you wish to successfully reduce a collection. Second arg will be a so called `pair`--that is a key-value pair of type `Array`. If the reduced collection is itself an `Array`, the key will be the index value. Object & Map will put their key in there. `reduce` implements a standard behaviour, you can transform any built-in JS collection type: Array, Object, Map, Set, Arguments, NodeList, etc. ...

`reduce(reducerFunction: Function, collection: AnyColl, initialValue: Any?) -> Any?`

### reducerFunction

`function (accumulator: Any, pair: Array) -> accumulatedValue`

### Example

```javascript
const coll = new Map([['a', 1], ['b', 2], ['c', 3]]);

const reducer = (a, [k, v]) => a + v;

const sum = reduce(reducer, coll, 0);
```

