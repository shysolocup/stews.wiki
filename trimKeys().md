<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # trimKeys()
> **Description:** removes unnecessary spaces from keys<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.trimKeys();
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["   abc 123   "] );
> let pair = new Soup( {"   abc   ": "   123   "} );
> 
> list = list.trimKeys(); // ["abc 123"]
> pair = pair.trimKeys(); // {"abc": "   123   "}
> ```