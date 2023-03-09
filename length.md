<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # length
> **Description:** The length of the stew/soup<br>
> **Returns:** `Number`<br>
> **Aliases:** size()<br>
> **Call:** object.length
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.length; // 4
> pair.length; // 2
> ```