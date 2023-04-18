<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # depth
> **Description:** Number of stuff in the bowl<br>
> **Returns:** `Number`<br>
> **Call:** object.depth
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
>
> let bowl = new Bowl(list1, list2);
>
> bowl.depth; // 2
> ```