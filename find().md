<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # find()
> **Description:** Finds all indexes of a given key<br>
> **Arguments:** `entry`(key)<br>
> **Aliases:** findIndexesOf(), findIndexes(), indexesOf()<br>
> **Returns:** `Array`<br>
> **Call:** object.find(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Soup( ["a", "a", "b", "c", "a", "d", "a", "a"] );
>
> list.find("a"); // [0, 1, 4, 6, 7]
> ```