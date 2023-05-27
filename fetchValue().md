<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # fetchValue()
> **Description:** alternate to [fetch()](https://github.com/nuttmegg/stews/wiki/fetch()) that lets you fetch by value instead of key or index<br>
> **Arguments:** `value`<br>
> **Returns:** `Object`<br>
> **Aliases:** fetchVal()<br>
> **Call:** object.fetchValue(value)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> pair.fetchValue("value0"); // { key: "key0", value: "value0", index: 0 }
> pair.fetchValue("value1"); // { key: "key1", value: "value1", index: 1 }
> ```