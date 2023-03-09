<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # pull()
> **Description:** Sets an entry to a new value<br>
> **Arguments:** `entry`: index or key, `value`<br>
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
> soupList.set('c', 'b'); // ['a', 'b', 'd']
> soupList.set(2, 'c'); // ['a', 'b', 'c']
>
> // objects
> let stewObj = new Stew( {"key": "other value", "key2": "another value"} ); // Map(1) { 'key' => 'other value', 'key2' => 'another value' }
> let soupObj = new Soup( {"key": "other value", "key2": "another value"} ); // {key: 'other value', key2: 'another value'}
>
> stewList.set('key', 'value'); // Map(1) { 'key' => 'value', 'key2' => 'another value' }
> soupList.set('key', 'value'); // {key: 'value', key2: 'another value'}
>
> stewList.set(1, 'other value'); // Map(1) { 'key' => 'value', 'key2' => 'other value' }
> soupList.set(1, 'other value'); // {key: 'value', key2: 'other value'}
> ```