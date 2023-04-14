<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # find()
> **Description:** Finds all indexes including something<br>
> **Arguments:** `entry`(word or Function), `?exact`<br>
> **Aliases:** findIndexes(), findIndexesOf(), allIndexesOf(), indexesOf(), findAll()<br>
> - findIndexes(), findIndexesOf(), allIndexesOf(), and indexesOf() have exact as true by default
> - find() and findAll() have exact false by default
>
> **Returns:** `Array`<br>
> **Calls:** 
> - object.find(entry, ?exact)
> - object.find((value, index) => {})
> - object.find((key, value, index) => {}) 
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Soup( ["entry", "thing", "entry1", "thing1", "this has thing", "this has entry"] );
> let pair = new Soup( {key: "value0", thing: "value0", thing1: "value1", key1: "value1", this_has_thing: "value2"} );
> 
> list.find("entry"); // [0, 2, 5]
> list.find("entry", true); // [0]
> list.find("thing"); // [1, 3, 4]
> 
> let listIndexes = list.find( (value, index) => { return value.includes("thing"); } ); // [1, 3, 4]
> list.scoop(listIndexes); // ["entry", "entry1", "this has entry"]
>
> pair.find("key"); // [0, 3]
> pair.find("key", true); // [0]
> pair.find("thing"); // [1, 2, 4]
>
> let pairIndexes = pair.find( (key, value, index) => { return key.includes("thing"); } ); // [1, 2, 4]
> pair.scoop(pairIndexes); // {key: "value0", key1: "value1"}
> ```