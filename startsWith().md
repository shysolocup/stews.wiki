<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # startsWith()
> **Description:** Checks if a stew/soup starts with one or more entries<br>
> **Arguments:** `entries... || Array`(key)<br>
> **Returns:** `Boolean`<br>
> **Call:** object.startsWith(entry1 ... entryX || Array);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1", "key2": "value2"} );
>
> list.startsWith("a"); // true
> list.startsWith("ab"); // true
> list.startsWith("a", "b"); // true
> list.startsWith("d"); // false
>
> pair.startsWith("key0"); // true
> pair.startsWith("key0key1"); // true
> pair.startsWith("key0", "key1"); // true
> pair.startsWith("key2"); // false
> ```