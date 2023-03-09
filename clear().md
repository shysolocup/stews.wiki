<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # clear()
> **Description:** deletes all entries<br>
> **Returns:** `None`<br>
> **Call:** object.clear();
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [1, 2, 3, 4] ); // Set(4) {1, 2, 3, 4}
> let soupList = new Soup( [1, 2, 3, 4] ); // [1, 2, 3, 4]
>
> stewList.clear(); // Set(0) {}
> soupList.clear(); // []
>
> // objects
> let stewObj = new Stew( {"key": "value", "other": "other"} ); // Map(2) { 'key' => 'value', 'other' => 'other' }
> let soupObj = new Soup( {"key": "value", "other": "other"} ); // {"key": "value", "other": "other"}
>
> stewObj.clear(); // Map(0) {}
> soupObj.clear(); // {}
> ```