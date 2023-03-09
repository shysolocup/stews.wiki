<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # shift()
> **Description:** deletes an entry at the front of the stew/soup<br>
> **Aliases:** unpull()<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`<br>
> **Call:** object.shift();
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [5, 1, 2, 3] ); // Set(4) {5, 1, 2, 3}
> let soupList = new Soup( [5, 1, 2, 3] ); // [5, 1, 2, 3]
>
> stewList.shift(); // Set(3) {1, 2, 3}
> soupList.shift(); // [1, 2, 3]
>
> // objects
> let stewObj = new Stew( {"other": "other", "key": "value"} ); // Map(2) { 'other' => 'other', 'key' => 'value' }
> let soupObj = new Soup( {"other": "other", "key": "value"} ); // {"other": "other", "key": "value"}
>
> stewObj.shift(); // Map(1) { 'key' => 'value' }
> soupObj.shift(); // {key: 'value'}
> ```