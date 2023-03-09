<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # includes()
> **Description:** Checks if a stew/soup has an entry<br>
> **Arguments:** `entry`(key)<br>
> **Aliases:** has(), contains()<br>
> **Returns:** `Boolean`<br>
> **Call:** object.includes(entry)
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
> pair.includes("key0"); // true
> pair.includes("key2"); // false
> ```