<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # replaceAll()
> **Description:** replaces **EVERY** instance of a word or character in a key with another<br>
> **Arguments:** `entry`: key, `value`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.replaceAll(entry, value);
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["thing0", "thing1", "thing2"] );
> let pair = new Soup( {"thing0": "value0", "thing1": "value1"} );
> 
> list = list.replaceAll("thing", "entry"); // ["entry0", "entry1", "entry2"]
> pair = pair.replaceAll("thing", "key"); // {key0: "value0", key1: "value1"}
> ```