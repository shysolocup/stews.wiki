<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # dump()
> **Description:** Dumps a stew/soup into a JSON file.<br>
> - write (w) deletes everything in the file then writes the new data in<br>
> - append (a) just edits the data in the file<br>
> - *only works for Node.JS because it uses fs*<br>
>
> **Arguments:** `file`, `type`, `?replacer`, `?indent`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.dump(file, ?replacer, ?value);
> ```js
> const { Stew, Soup } = require('stews');
>
> let stew = new Stew( {"key0": "value0", "key1": "value1"} ); // Map(1) { 'key0' => 'value0', 'key1' => 'value1' }
> let soup = new Soup( {"key0": "value0", "key1": "value1"} ); // {key0: 'value0', key1: 'value1'}
>
> stew.dump("./file.json", "w"); // overwrite without indent
> stew.dump("./file.json", "w", null, 4); // overwrite with indent
>
> stew.dump("./file.json", "a"); // append without indent
> stew.dump("./file.json", "a", null, 4); // append with indent
>
> soup.dump("./file.json", "w"); // overwrite without indent
> soup.dump("./file.json", "w", null, 4); // overwrite with indent
>
> soup.dump("./file.json", "a"); // append without indent
> soup.dump("./file.json", "a", null, 4); // append with indent
> ```