<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # reverse()
> **Description:** Reverses each entry of a stew/soup<br>
> **Returns:** `Stew/Soup`<br>
> **Aliases:** flip()<br>
> **Call:** object.reverse();
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> list.reverse(); // ["d", "c", "b", "a"]
>
> pair.reverse(); // {"c": 3, "b": 2, "a": 1}
> ```