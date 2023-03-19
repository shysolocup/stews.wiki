<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew.fromEntries()
> **Description:** Works the same as Object.fromEntries() except for stews<br>
> **Arguments:** `Array`<br>
> **Returns:** `[class Stew]`<br>
> **Call:** Stew.fromEntries(Array);
> ```js
> const { Stew } = require('stews');
>
> let entries = [ ["key0", "value0"], ["key1", "value1"] ];
>
> let stew = Stew.fromEntries(entries); // Stew { insides: Map(2) { 'key0' => 'value0', 'key1' => 'value1'}, type: "pair" }
> ```