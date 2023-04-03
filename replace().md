<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # replace()
> **Description:** replaces **ONE** instance of a word or character in a key with another<br>
> **Arguments:** `entry`: key, `value`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.replace(entry, value);
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["abc", "12f"] );
> let pair = new Soup( {"key0": "value0", "keyB": "value1"} );
> 
> list = list.replace("12", "de"); // ["abc", "def"]
> pair = pair.replace("B", "1"); // {key0: "value0", key1: "value1"}
> ```