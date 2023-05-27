<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # sort()
> **Description:** Sorts each entry of a stew/soup<br>
> **Arguments:** `?compareFunction`<br>
> **Returns:** `Stew/Soup`<br>
> **Calls:** 
> - object.sort();
> - object.sort( (a, b) => {} );
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["d", "c", "a", "b"] );
> let pair = new Stew( {"c": 3, "a": 1, "b": 2} );
>
> list.sort(); // ["a", "b", "c", "d"]
>
> pair.sort(); // {"a": 1, "b": 2, "c": 3}
>
> list.sort( (a, b) => { return b - a; } ); // ["d", "c", "b", "a"]
>
> pair.sort( (a, b) => { return b - a; } ); // {"c": 3, "b": 2, "a": 1}
> ```