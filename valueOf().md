<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # valueOf()
> **Description:** Finds a value from a given index or key<br>
> **Arguments:** `entry`(index or key)<br>
> **Returns:** `Value`<br>
> **Call:** object.valueOf(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.valueOf("a"); // "a"
> list.valueOf(0); // "a"
>
> pair.valueOf("key0"); // "value0"
> pair.valueOf(0); // "value0"
> ```