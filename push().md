<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # push()
> **Description:** Adds an entry to the back of the stew/soup<br>
> **Arguments:** `entry`, `?value`<br>
> **Returns:** `None`<br>
> **Aliases:** add(), push_back()<br>
> **Call:** object.push(entry, ?value);
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [1, 2, 3] ); // Set(3) {1, 2, 3}
> let soupList = new Soup( [1, 2, 3] ); // [1, 2, 3]
>
> stewList.push(4); // Set(4) {1, 2, 3, 4}
> soupList.push(4); // [1, 2, 3, 4]
>
> // objects
> let stewObj = new Stew( {"key": "value"} ); // Map(1) { 'key' => 'value' }
> let soupObj = new Soup( {"key": "value"} ); // {key: 'value'}
>
> stewObj.push("other key", "other value"); // Map(2) { 'key' => 'value', 'other key' => 'other value' }
> soupObj.push("other key", "other value"); // {key: 'value', 'other key': 'other value'}
> ```