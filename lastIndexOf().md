<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # lastIndexOf()
> **Description:** Finds the last index of a given key<br>
> **Aliases:** findLast()<br>
> **Arguments:** `entry`(key)<br>
> **Returns:** `Number`<br>
> **Call:** object.lastIndexOf(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Soup( ["a", "a", "b", "c", "a", "d", "a", "a"] );
>
> list.lastIndexOf("a"); // 7
> ```