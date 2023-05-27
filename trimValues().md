<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # trimValues()
> **Description:** removes unnecessary spaces from values<br>
> **Returns:** `Stew/Soup`<br>
> **Aliases:** trimVals()<br>
> **Call:** object.trimValues();
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["   abc 123   "] );
> let pair = new Soup( {"   abc   ": "   123   "} );
> 
> list = list.trimValues(); // ["abc 123"]
> pair = pair.trimValues(); // {"   abc   ": "123"}
> ```