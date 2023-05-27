<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # trim()
> **Description:** removes unnecessary spaces from string keys or values<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.trim();
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["   abc 123   "] );
> let pair = new Soup( {"   abc   ": "   123   "} );
> 
> list = list.trim(); // ["abc 123"]
> pair = pair.trim(); // {"abc": "123"}
> ```