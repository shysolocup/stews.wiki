<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # joinValues()
> **Description:** joins the values into a string<br>
> **Arguments:** `?joiner`<br>
> **Returns:** `String`<br>
> **Call:** object.joinValues(?joiner);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) { "a", "b", "c", "d" }
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> list.joinValues(); // a,b,c,d
> pair.joinValues(); // 1,2,3
>
> list.joinValues(""); // abcd
> pair.joinValues(""); // 123
>
> list.joinValues(" "); // a b c d
> pair.joinValues(" "); // 1 2 3
>
> list.joinValues(", "); // a, b, c, d
> pair.joinValues(", "); // 1, 2, 3
> ```