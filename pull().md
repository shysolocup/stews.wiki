<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # pull()
> **Description:** Adds an entry to the front of the stew/soup<br>
> **Arguments:** `entry`, `?value`<br>
> **Returns:** `None`<br>
> **Aliases:** unshift(), push_front()<br>
> **Call:** object.pull(entry, ?value);
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [2, 3, 4] ); // Set(3) {2, 3, 4}
> let soupList = new Soup( [2, 3, 4] ); // [2, 3, 4]
>
> stewList.pull(1); // Set(4) {1, 2, 3, 4}
> soupList.pull(1); // [1, 2, 3, 4]
>
> // objects
> let stewObj = new Stew( {"other key": "other value"} ); // Map(1) { 'other key' => 'other value' }
> let soupObj = new Soup( {"other key": "other value"} ); // {'other key': 'other value'}
>
> stewObj.pull("key", "value"); // Map(2) { 'key' => 'value', 'other key' => 'other value' }
> soupObj.pull("key", "value"); // {key: 'value', 'other key': 'other value'}
> ```