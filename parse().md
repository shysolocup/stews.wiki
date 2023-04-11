<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # parse()
> **Description:** Automatically parses a JSON string into a stew or soup<br>
> **Arguments:** `String`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Calls:** 
> - Stew.parse(String);
> - Soup.parse(String);
> ```js
> const { Stew, Soup } = require('stews');
>
> let json = JSON.stringify( {"key0": "value0", "key1": "value1"} ); // "{"key0":"value0","key1":"value1"}"
>
> Stew.parse(json); // Stew { insides: Map(2) { 'key0' => 'value0', 'key1' => 'value1'}, type: "pair" }
>
> Soup.parse(json); // Stew { insides: { key0: 'value0', key1: 'value1'}, type: "pair" }
> ```