<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # includesFor()
> **Description:** Lets you check if a stew/soup includes multiple things without having to use a full for loop<br>
> **Arguments:** `Array`<br>
> **Aliases:** hasFor(), containsFor()<br>
> **Returns:** `Boolean`<br>
> **Call:** object.includesFor(array)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.includesFor( ["a", "e"] ); // true
> list.includesFor( ["e", "d"] ); // true
> list.includesFor( ["e", "f"] ); // false 
>
> pair.includesFor( ["key0", "key2"] ); // true
> pair.includesFor( ["key2, "key1"] ); // true
> pair.includesFor( ["key2", "key3"] ); // false
> ```