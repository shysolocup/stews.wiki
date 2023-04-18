<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # grab()
> **Description:** Gets an entry from a bowl by index<br>
> **Arguments:** `index`<br>
> **Returns:** `entry`<br>
> **Call:** object.grab(index)
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
>
> let bowl = new Bowl(list1, list2);
>
> bowl.grab(0); // Stew { insides: Set(2) { "a", "b" }, type: 'list' }
> bowl.grab(1); // Soup { insides: ["c", "d"], type: 'list' }
> ```