<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # values
> **Description:** Returns an array of values<br>
> **Returns:** `Array`<br>
> **Call:** object.values
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.values; // [1, 2, 3, 4]
> list.values[0]; // 1
>
> pair.values; // ["value0", "value1"]
> pair.keys[0]; // "value0"
> ```