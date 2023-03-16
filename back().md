<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # back()
> **Description:** Gets the last entry in the stew/soup<br>
> **Arguments:** `?offset`<br>
> **Aliases:** last(), end()<br>
> **Returns:** `Object(key, value, index) || value`<br>
> **Call:** object.back(?offset);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.back(); // "d"
> pair.back(); // {key: "key1", value: "value1", index: 1}
> ```