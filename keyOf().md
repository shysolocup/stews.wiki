<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # keyOf()
> **Description:** Finds a key from a given index or key<br>
> **Arguments:** `entry`(index key or value)<br>
> **Returns:** `Key`<br>
> **Call:** object.keyOf(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.keyOf("a"); // "a"
> list.keyOf(0); // "a"
>
> pair.keyOf("value0"); // "key0"
> pair.keyOf("key0") // "key0"
> pair.keyOf(0); // "key0"
> ```