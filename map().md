<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # map()
> **Description:** Lets you go through each entry and edit it<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`, `Stew/Soup`<br>
> **Calls:** 
> - object.map( (key, value, index) => {});
> - object.map( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> list = list.map( (value, index) => {
>		return value * 10; // [10, 20, 30, 40]
> });
>
> pair = pair.map( (key, value, index) => {
>		return value * 10; // {"a": 10, "b": 20, "c": 30}
> });
> ```