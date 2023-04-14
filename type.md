<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # type
> **Description:** The type of a stew or soup (list or pair)<br>
> **Returns:** `list || pair`<br>
> **Call:** object.type
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ['a', 'b', 'c', 'd'] );
> list.type; // "list"
>
> let pair = new Stew( { key0: 'value0', key1: 'value1' } );
> pair.type; // "pair"
> ```