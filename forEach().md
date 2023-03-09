<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # forEach()
> **Description:** Lets you go through each entry in a stew/soup<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`<br>
> **Calls:** 
> - object.forEach( (key, value, index) => {});
> - object.forEach( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.forEach( (value, index) => {
>		console.log(value, index);
>		// a 0
>		// b 1
>		// c 2
>		// d 3 
> });
>
> pair.forEach( (key, value, index) => {
>		console.log(key, value, index);
>		// key0 value0 0
>		// key1 value1 1
> });
> ```