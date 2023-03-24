<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # flat()
> **Description:** Flattens list stews/soups<br>
> **Arguments:** `?depth`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.flat(?depth);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( [1, [2, [3, [4]]]] );
>
> list.flat(); // [1, 2, [3, [4]]]
> list.flat(2); // [1, 2, 3, [4]]
> list.flat(3); // [1, 2, 3, 4]
> ```