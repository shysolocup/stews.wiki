<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # toLowerCase()
> **Description:** turns every string (key or value) to lowercase<br>
> **Arguments:** `indexes` <br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.toLowerCase();
> ```js
> const { Stew, Soup } = require('stews');
> 
> let list = new Soup( ["ABC", "DEF"] );
> let pair = new Soup( {"KEY0": "VALUE0", "KEY1": "VALUE1"} );
> 
> list = list.toLowerCase(); // ["abc", "def"]
> pair = pair.toLowerCase(); // {key0: "value0", key1: "value1"}
> ```