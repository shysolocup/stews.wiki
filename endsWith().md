<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # endsWith()
> **Description:** Checks if a stew/soup ends with one or more entries<br>
> **Arguments:** `entries... || Array`(key)<br>
> **Returns:** `Boolean`<br>
> **Call:** object.endsWith(entry1 ... entryX || Array);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1", "key2": "value2"} );
>
> list.endsWith("d"); // true
> list.endsWith("cd"); // true
> list.endsWith("c", "d"); // true
> list.endsWith("a"); // false
>
> pair.endsWith("key2"); // true
> pair.endsWith("key1key2"); // true
> pair.endsWith("key1", "key2"); // true
> pair.endsWith("key0"); // false
> ```