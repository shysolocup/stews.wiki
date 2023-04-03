<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # set()
> **Description:** Sets an entry to a new value<br>
> **Arguments:** `entry`: index or key, `value`<br>
> **Aliases:** edit(), replace()<br>
> **Returns:** `None`<br>
> **Call:** object.set(entry, value);
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( ['a', 'c', 'd'] ); // Set(3) {'a', 'c', 'd'}
> let soupList = new Soup( ['a', 'c', 'd'] ); // ['a', 'c', 'd']
>
> stewList.set('c', 'b'); // Set(3) {'a', 'b', 'd'}
> stewList.set(2, 'c'); // Set(3) {'a', 'b', 'c'}
>
> stewList.c = "b";
> stewList["c"] = "b";
> stewList[2] = "c";
>
> soupList.set('c', 'b'); // ['a', 'b', 'd']
> soupList.set(2, 'c'); // ['a', 'b', 'c']
>
> soupList.c = "b";
> soupList["c"] = "b";
> soupList[2] = "c";
> ```
> ```js
> // pairs
> let stewObj = new Stew( {"key": "other value", "key2": "another value"} ); // Map(1) { 'key' => 'other value', 'key2' => 'another value' }
> let soupObj = new Soup( {"key": "other value", "key2": "another value"} ); // {key: 'other value', key2: 'another value'}
>
> stewObj.set('key', 'value'); // Map(1) { 'key' => 'value', 'key2' => 'another value' }
> stewObj.set(1, 'other value'); // Map(1) { 'key' => 'value', 'key2' => 'other value' }
>
> stewObj['key'] = 'value';
> stewObj.key = "value";
> stewObj[0] = "value";
>
> soupObj.set('key', 'value'); // {key: 'value', key2: 'another value'}
> soupObj.set(1, 'other value'); // {key: 'value', key2: 'other value'}
>
> soupObj['key'] = 'value';
> soupObj.key = "value";
> soupObj[0] = "value";
> ```