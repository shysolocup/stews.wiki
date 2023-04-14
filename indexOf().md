<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # indexOf()
> **Description:** Finds an index from a given key<br>
> **Arguments:** `entry`(key)<br>
> **Aliases:** indexOfKey(), firstIndexOf(), findFirst()<br>
> **Returns:** `Number`<br>
> **Call:** object.indexOf(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.indexOf("a"); // 0
> list.indexOf("b"); // 1
>
> pair.indexOf("key0"); // 0
> pair.indexOf("key1"); // 1
> ```