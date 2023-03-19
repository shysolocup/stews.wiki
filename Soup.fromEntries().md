<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Soup.fromEntries()
> **Description:** Works the same as Object.fromEntries() except for soups<br>
> **Arguments:** `Array`<br>
> **Returns:** `[class Soup]`<br>
> **Call:** Soup.fromEntries(Array);
> ```js
> const { Soup } = require('stews');
>
> let entries = [ ["key0", "value0"], ["key1", "value1"] ];
>
> let soup = Soup.fromEntries(entries); // Soup { insides: { 'key0': 'value0', 'key1': 'value1'}, type: "pair" }
> ```