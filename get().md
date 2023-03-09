<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # get()
> **Description:** Gets info using a given index or key<br>
> **Arguments:** `entry`(index or key)<br>
> **Aliases:** fetch(), find()<br>
> **Returns:** `Value`<br>
> **Call:** object.get(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> // lists
> list.get('a'); // "a"
> pair["a"]; // "a"
> pair.a; // "a"
>
> list.get(0); // "a"
> list[0]; // "a"
>
>
> // pairs
> pair.get("key0"); // "value0"
> pair["key0"]; // "value0"
> pair.key0; // "value0"
>
> pair.get(0); // "value0"
> pair[0]; // "value0"
> ```