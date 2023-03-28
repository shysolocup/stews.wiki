<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # entryOf()
> **Description:** Finds an entry from a given index or key<br>
> **Arguments:** `entry`(index or key)<br>
> **Returns:** `Array`<br>
> **Call:** object.entryOf(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.entryOf("a"); // ['0', 'a']
> list.entryOf(0); // ['0', 'a']
>
> pair.entryOf("key0"); // ['key0', 'value0']
> pair.entryOf(0); // ['key0', 'value0']
> ```