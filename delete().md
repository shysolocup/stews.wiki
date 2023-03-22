<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # delete()
> **Description:** deletes an entry<br>
> **Arguments:** `entry`: index or key<br>
> **Aliases:** del(), remove(), rem()<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`<br>
> **Calls:** 
> - object.delete(entry);
> - delete object[entry];
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let stewList = new Stew( [1, 'a', 2, 3] ); // Set(4) {1, 'a', 2, 3}
> let soupList = new Soup( [1, 'a', 2, 3] ); // [1, 'a', 2, 3]
>
> // list key
> stewList.delete('a'); // Set(3) { 1, 2, 3 }
> soupList.delete('a'); // [1, 2, 3]
>
> // list index
> stewList.delete(1); // Set(3) { 1, 2, 3 }
> soupList.delete(1); // [1, 2, 3]
>
> // other way
> delete stewList[1]; // Set(3) { 1, 2, 3 }
> delete stewList["a"]; // Set(3) { 1, 2, 3 } 
> delete stewList.a; // Set(3) { 1, 2, 3 }
>
> delete soupList[1]; // [1, 2, 3]
> delete soupList["a"]; // [1, 2, 3]
> delete soupList.a; // [1, 2, 3]
> ```
> ```js
> const { Stew, Soup } = require('stews');
>
> // objects
> let stewObj = new Stew( {"a": 1, "c": 3, "b": 2} ); // Map(3) { 'a' => 1, 'c' => 3, 'b' => 2 }
> let soupObj = new Soup( {"a": 1, "c": 3, "b": 2} ); // {'a': 1, 'c': 3, 'b': 2}
>
> // object key
> stewObj.delete('c'); // Map(2) { 'a' => 1, 'b' => 2 }
> soupObj.delete('c'); // {'a': 1, 'b': 2}
>
> // object index
> stewObj.delete(1); // Map(2) { 'a' => 1, 'b' => 2 }
> soupObj.delete(1); // {'a': 1, 'b': 2}
>
> // other way
> delete stewObj[1]; // Map(2) { 'a' => 1, 'b' => 2 }
> delete stewObj["c"]; // Map(2) { 'a' => 1, 'b' => 2 }
> delete stewObj.c; // Map(2) { 'a' => 1, 'b' => 2 }
>
> delete soupObj[1]; // {'a': 1, 'b': 2}
> delete soupObj["a"]; // {'a': 1, 'b': 2} 
> delete soupObj.a; // {'a': 1, 'b': 2}
> ```