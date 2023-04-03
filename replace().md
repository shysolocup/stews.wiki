<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # replace()
> **Description:** replaces **ONLY ONE** instance of a word or character in a key with another<br>
> **Arguments:** `entry`: key, `value`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.replace(entry, value);
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["thing0", "thing1", "thing2"] );
> let pair = new Soup( {"thing0": "value0", "thing1": "value1"} );
> 
> list = list.replace("thing", "entry"); // ["entry0", "thing1", "thing2"]
> pair = pair.replace("thing", "key"); // {key0: "value0", thing1: "value1"}
> ```