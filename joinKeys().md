<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # joinKeys()
> **Description:** joins the keys into a string<br>
> **Arguments:** `?joiner`<br>
> **Returns:** `String`<br>
> **Call:** object.joinKeys(?joiner);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) { "a", "b", "c", "d" }
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> list.joinKeys(); // a,b,c,d
> pair.joinKeys(); // a,b,c
>
> list.joinKeys(""); // abcd
> pair.joinKeys(""); // abc
>
> list.joinKeys(" "); // a b c d
> pair.joinKeys(" "); // a b c
>
> list.joinKeys(", "); // a, b, c, d
> pair.joinKeys(", "); // a, b, c
> ```