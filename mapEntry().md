<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # mapEntry()
> **Description:** Lets you go through each entry and edit its entry<br>
> **Returns:** `Stew/Soup`<br>
> **Calls:** 
> - object.mapEntry( (key, value, index) => {});
> - object.mapEntry( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( [1, 2, 3, 4] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> list = list.mapEntry( (value, index) => {
>		return value * 10; // [10, 20, 30, 40]
> });
>
> pair = pair.mapEntry( (key, value, index) => {
>		return [`${key}${index}`, value * 10]; // {"a0": 10, "b1": 20, "c2": 30}
> });
> ```