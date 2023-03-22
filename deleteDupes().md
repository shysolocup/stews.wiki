<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # deleteDupes()
> **Description:** deletes duplicate entries from a soup list<br>
> **Aliases:** delDupes(), removeDupes(), remDupes()<br>
> **Returns:** `[class Soup]`<br>
> **Calls:** object.deleteDupes();
> ```js
> const { Soup } = require('stews');
>
> let list = new Soup( [1, 1, 1, 2, 2, 3, 3, 3, 3] ); // Soup { insides: [1, 1, 1, 2, 2, 3, 3, 3, 3], type: "list" }
>
> list = list.deleteDupes(); // Soup { insides: [1, 2, 3], type: "list" }
> ```