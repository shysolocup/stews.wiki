<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # multiDelete()
> **Description:** deletes multiple entries (unfortunately doesn't work with indexes)<br>
> **Arguments:** `Array`<br>
> **Aliases:** multiDel(), multiRemove(), multiRem()<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.multiDelete(Array);<br>
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c"] );
> let pair = new Stew( {"a": 0, "b": 1, "c": 2} );
>
> list.multiDelete(["a", "c"]); // ["b"]
> pair.multiDelete(["a", "c"]); // {"b": 1}
> ```