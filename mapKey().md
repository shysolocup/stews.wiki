<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # mapKey()
> **Description:** Lets you go through each entry and edit it's key<br>
> **Returns:** `Stew/Soup`<br>
> **Calls:** 
> - object.mapKey( (key, value, index) => {});
> - object.mapKey( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> list = list.mapKey( (value, index) => {
>		return value * 10; // [10, 20, 30, 40]
> });
>
> pair = pair.mapKey( (key, value, index) => {
>		return `${key}${index}`; // {"a0": 1, "b1": 2, "c2": 3}
> });
> ```