<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Soup.parse()
> **Description:** Automatically parses a JSON string into a soup<br>
> **Arguments:** `String`<br>
> **Returns:** `[class Soup]`<br>
> **Call:** Soup.parse(String);
> ```js
> const { Soup } = require('stews');
>
> let json = JSON.stringify( {"key0": "value0", "key1": "value1"} ); // "{"key0":"value0","key1":"value1"}"
>
> let stew = Soup.parse(json); // Soup { insides: { 'key0': 'value0', 'key1': 'value1'}, type: "pair" }
> ```