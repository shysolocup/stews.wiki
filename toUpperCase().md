<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # toUpperCase()
> **Description:** turns every string (key or value) to uppercase<br>
> **Arguments:** `indexes` <br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.toUpperCase();
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["abc", "def"] );
> let pair = new Soup( {"key0": "value0", "key1": "value1"} );
> 
> list = list.toUpperCase(); // ["ABC", "DEF"]
> pair = pair.toUpperCase(); // {KEY0: "VALUE0", KEY1: "VALUE1"}
> ```