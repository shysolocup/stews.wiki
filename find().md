<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # find()
> **Description:** Finds all indexes including something<br>
> **Arguments:** `entry`(word or Function)<br>
> **Aliases:** findIndexes(), findIndexesOf(), indexesOf()<br>
> **Returns:** `Array`<br>
> **Calls:** 
> - object.find(entry)
> - object.find((value, index) => {})
> - object.find((key, value, index) => {}) 
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Soup( ["entry", "thing", "entry", "thing1", "this has thing", "entry"] );
> let pair = new Soup( {key0: "value0", thing: "value0", thing1: "value1", key1: "value1", this_has_thing: "value2"} );
> 
> list.find("entry"); // [0, 2, 5]
> list.find("thing"); // [1, 3, 4]
> 
> let listIndexes = list.find( (value, index) => { return value.includes("thing"); } ); // [1, 3, 4]
> list.scoop(listIndexes); // ["entry", "entry", "entry"]
>
> pair.find("key"); // [0, 3]
> pair.find("thing"); // [1, 2, 4]
>
> let pairIndexes = pair.find( (key, value, index) => { return key.includes("thing"); } ); // [1, 2, 4]
> pair.scoop(pairIndexes); // {key0: "value0", key1: "value1"}
> ```