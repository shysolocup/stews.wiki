<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # front()
> **Description:** Gets the first entry in the stew/soup<br>
> **Arguments:** `?offset`<br>
> **Aliases:** first(), start()<br>
> **Returns:** `Object(key, value, index) || value`<br>
> **Call:** object.front(?offset);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.front(); // "a"
> pair.front(); // {key: "key0", value: "value0", index: 0}
> ```