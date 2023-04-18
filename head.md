<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # head
> **Description:** The first entry in the [contents](https://github.com/nuttmegg/stews/wiki/contents) and what dictates what some functions return, essentially the main entry<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.head
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
>
> let bowl = new Bowl(list1, list2);
>
> bowl.head; // Stew { insides: Set(2) { "a", "b" }, type: 'list' }
> ```