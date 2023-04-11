<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # fromEntries()
> **Description:** Works the same as Object.fromEntries() except for stews and soups<br>
> **Arguments:** `Array`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Calls:** 
> - Stew.fromEntries(Array);
> - Soup.fromEntries(Array);
> ```js
> const { Stew, Soup } = require('stews');
>
> let entries = [ ["key0", "value0"], ["key1", "value1"] ];
>
> Stew.fromEntries(entries); // Stew { insides: Map(2) { 'key0' => 'value0', 'key1' => 'value1'}, type: "pair" }
>
> Soup.fromEntries(entries); // Stew { insides: { key0: 'value0', key1: 'value1'}, type: "pair" }
> ```