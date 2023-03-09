<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # toString()
> **Description:** turns a stew/soup into a string<br>
> **Returns:** `String`<br>
> **Call:** object.toString();
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) { "a", "b", "c", "d" }
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> list.toString(); // a,b,c,d
> pair.toString(); // a,1,b,2,c,3
> ```