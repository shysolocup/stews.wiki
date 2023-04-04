<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Iteration
> **Description:** Lets you iterate through each entry in a stew/soup
> ```js
> const { Stew } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "c"] );
> let pair = new Stew( {key0: "value0", key1: "value1", key2: "value2"} );
>
> let [ listA, listB, listC, listD ] = list; // a b c d
> let [ pair0, pair1, pair2 ] = pair; // ["key0", "value0"] ["key1", "value1"] ["key2", "value2"]
>
> for ( value of list) {
>    console.log(value);
> }
>
> for ( [key, value] of pair) {
>    console.log(key, value);
> }