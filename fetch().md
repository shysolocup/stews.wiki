<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # fetch()
> **Description:** fetch works similarly to [get()](https://github.com/nuttmegg/stews/wiki/get()) but it gets the full entry instead of just the value.<br>
> **Arguments:** `entry`(index or key)<br>
> **Returns:** `Object`<br>
> **Call:** object.fetch(entry)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.fetch(0); // { value: "a", index: 0 }
> list.fetch(1); // { value: "b", index: 1 }
> list.fetch("c"); // { value: "c", index: 2 }
>
> pair.fetch(0); // { key: "key0", value: "value0", index: 0 }
> pair.fetch(1); // { key: "key1", value: "value1", index: 1 }
> pair.fetch("key1"); // { key: "key1", value: "value1", index: 1 }
> ```