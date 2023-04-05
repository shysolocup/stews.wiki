<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # join()
> **Description:** joins the keys into a string<br>
> **Arguments:** `?joiner`<br>
> **Aliases:** joinKeys()<br>
> **Returns:** `String`<br>
> **Call:** object.join(?joiner);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) { "a", "b", "c", "d" }
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> list.join(); // a,b,c,d
> pair.join(); // a,b,c
>
> list.join(""); // abcd
> pair.join(""); // abc
>
> list.join(" "); // a b c d
> pair.join(" "); // a b c
>
> list.join(", "); // a, b, c, d
> pair.join(", "); // a, b, c
> ```