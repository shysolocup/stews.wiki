<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # dump()
> **Description:** Dumps a stew/soup into a JSON file. *only works for Node.JS because it uses FS*<br>
> **Arguments:** `file`, `?replacer`, `?indent`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.dump(file, ?replacer, ?value);
> ```js
> const { Stew, Soup } = require('stews');
>
> let stew = new Stew( {"key0": "value0", "key1": "value1"} ); // Map(1) { 'key0' => 'value0', 'key1' => 'value1' }
> let soup = new Soup( {"key0": "value0", "key1": "value1"} ); // {key0: 'value0', key1: 'value1'}
>
> stew.dump("./file.json"); // without indent
> stew.dump("./file.json", null, 4); // with indent
>
> soup.dump("./file.json"); // without indent
> soup.dump("./file.json", null, 4); // with indent
> ```