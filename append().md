<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # append()
> **Description:** Adds an entry at a given index in a stew/soup<br>
> **Arguments:** `index`, `key`, `?value`<br>
> **Returns:** `None`<br>
> **Aliases:** insert(), push_to(), push_at()<br>
> **Call:** object.append(index, key, ?value);<br>
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key2": "value2", "key3": "value3"} );
>
> list.append(1, "b"); // Set(4) {"a", "b", "c", "d"}
> pair.append(1, "key1", "value1"); // Map(4) { key0 => "value0", key1 => "value1", key2 => "value2", key3 => "value3" } 
>
> ```