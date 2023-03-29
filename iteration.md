<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Iteration
> **Description:** Lets you iterate through each entry in a stew/soup using for..of
> ```js
> const { Stew } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "c"] );
> let pair = new Stew( {key0: "value0", key1: "value1", key2: "value2"} );
>
> let [ listA, listB, listC, listD ] = list; // ["a", 0] ["b", 1] ["c", 2] ["d", 3]
> let [ pair0, pair1, pair2 ] = pair; // ["key0", "value0", 0] ["key1", "value1", 1] ["key2", "value2", 2]
>
> for ( [value, index] of list) {
>    console.log(value, index);
> }
>
> for ( [key, value, index] of pair) {
>    console.log(key, value, index);
> }