<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # scoop()
> **Description:** deletes multiple entries from keys or indexes because you can't do it with normal means *js jank moment*<br>
> **Arguments:** `entry... || Function || Array`(key or index)<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.scoop(entry1 ... entryX || Function || Array);<br>
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"a": 0, "b": 1, "c": 2, "d": 3} );
>
> // normal method
> list.scoop(0, "c", 3); // ["b"]
> pair.scoop([0, "c", 3]); // {"b": 1}
>
>
> // function method
> list.scoop( (value, index) => {
> 	return index < 1 || value == "d"; // ["b", "c"]
> });
>
> pair.scoop( (key, value, index) => {
> 	return index < 1 || key == "d"; // { "b": 1, "c": 2}
> });
> ```