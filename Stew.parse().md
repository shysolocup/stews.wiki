<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew.parse()
> **Description:** Automatically parses a JSON string into a stew<br>
> **Arguments:** `String`<br>
> **Returns:** `[class Stew]`<br>
> **Call:** Stew.parse(String);
> ```js
> const { Stew } = require('stews');
>
> let json = JSON.stringify( {"key0": "value0", "key1": "value1"} ); // "{"key0":"value0","key1":"value1"}"
>
> let stew = Stew.parse(json); // Stew { insides: Map(2) { 'key0' => 'value0', 'key1' => 'value1'}, type: "pair" }
> ```