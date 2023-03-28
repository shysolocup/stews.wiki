<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # scoop()
> **Description:** deletes multiple entries from keys or indexes<br>
> **Arguments:** `entry... || Array`(key or index)<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.scoop(entry1 ... entryX || Array);<br>
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"a": 0, "b": 1, "c": 2, "d": 3} );
>
> list.scoop(0, "c", 3); // ["b"]
> pair.scoop([0, "c", 3]); // {"b": 1}
> ```