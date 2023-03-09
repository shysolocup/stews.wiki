<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # rename()
> **Description:** Changes the name of a key<br>
> **Arguments:** `entry(key or index)`, `new name`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.rename(entry, name);
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["b", "c"] );
> let pair = new Stew( {"b": 1, "c": 2} );
>
> list.rename("b", "a"); // ["a", "c"]
> pair.rename("b", "a"); // {"a": 1, "c": 2}
>
> list.rename(1, "b"); // ["a", "b"]
> pair.rename(1, "b"); // {"a": 1, "b": 2}
> ```