<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # includes()
> **Description:** Checks if a stew/soup has an entry or multiple entries<br>
> **Arguments:** `entries...`(key)<br>
> **Aliases:** has(), contains()<br>
> **Returns:** `Boolean`<br>
> **Call:** object.includes(entry1 ... entryX);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.includes("a"); // true
> list.includes("e"); // false
>
> list.includes("e", "a"); // true
> list.includes("e", "f"); // false
>
> pair.includes("key0"); // true
> pair.includes("key2"); // false
>
> pair.includes("key2", "key0"); // true
> pair.includes("key2", "key3"); // false
> ```