<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # entries
> **Description:** Returns an array of entries<br>
> **Returns:** `Array`<br>
> **Call:** object.entries
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ['a', 'b', 'c', 'd'] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.entries; // [ ['0', 'a'], [1, 'b'], [2, 'c'], [3, 'd'] ]
> list.entries[0]; // ['0', 'a']
>
> pair.entries; // [ ['key0', 'value0'], ['key1', 'value1'] ]
> pair.entries[0]; // ['key0', 'value0']
> ```