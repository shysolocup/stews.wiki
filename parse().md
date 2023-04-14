<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # parse()
> **Description:** Parses an object or array from a string<br>
> **Arguments:** `String`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Calls:** 
> - Stew.parse(String);
> - Soup.parse(String);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = '["a","b","c","d"]';
> let pair = '{"key0":"value0","key1":"value1"}';
>
> Stew.parse(list); // Stew { insides: Set(4) { "a", "b", "c", "d" }, type: "list" }
> Soup.parse(list); // Soup { insides: ["a", "b", "c", "d"], type: "list" }
>
> Stew.parse(pair); // Stew { insides: Map(2) { 'key0' => 'value0', 'key1' => 'value1'}, type: "pair" }
> Soup.parse(pair); // Soup { insides: { key0: 'value0', key1: 'value1'}, type: "pair" }
> ```