<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # keys
> **Description:** Returns an array of keys<br>
> **Returns:** `Array`<br>
> **Call:** object.keys
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.keys; // [1, 2, 3, 4]
> list.keys[0]; // 1
>
> pair.keys; // ["key0", "key1"]
> pair.keys[0]; // "key0"
> ```