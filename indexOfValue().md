<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # indexOfValue()
> **Description:** Finds an index from a given value<br>
> **Arguments:** `entry`(value)<br>
> **Returns:** `Number`<br>
> **Call:** object.indexOfValue(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.indexOfValue("a"); // 0
> list.indexOfValue("b"); // 1
>
> pair.indexOfValue("value0"); // 0
> pair.indexOfValue("value1"); // 1
> ```