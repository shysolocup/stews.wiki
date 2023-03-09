<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # pop()
> **Description:** deletes an entry at the back of the stew/soup<br>
> **Aliases:** unpush()<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`<br>
> **Call:** object.pop();
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [1, 2, 3, 5] ); // Set(4) {1, 2, 3, 5}
> let soupList = new Soup( [1, 2, 3, 5] ); // [1, 2, 3, 5]
>
> stewList.pop(); // Set(3) {1, 2, 3}
> soupList.pop(); // [1, 2, 3]
>
> // objects
> let stewObj = new Stew( {"key": "value", "other": "other"} ); // Map(2) { 'key' => 'value', 'other' => 'other' }
> let soupObj = new Soup( {"key": "value", "other": "other"} ); // {"key": "value", "other": "other"}
>
> stewObj.pop(); // Map(1) { 'key' => 'value' }
> soupObj.pop(); // {key: 'value'}
> ```