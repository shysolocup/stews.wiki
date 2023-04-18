<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # content
> **Description:** The contents in the bowl and what lets you make chain changes<br>
> **Returns:** `Soup`<br>
> **Call:** object.content
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
>
> let bowl = new Bowl(list1, list2);
>
> bowl.contents; // Soup { insides: [ [Stew], [Soup] ], type: 'list' }
> ```