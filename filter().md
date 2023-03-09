<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # filter()
> **Description:** goes through each entry to check and filter out given information<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`, `Stew/Soup`<br>
> **Calls:** 
> - object.filter( (key, value, index) => {});
> - object.filter( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) {"a", "b", "c", "d"}
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3}
>
> list = list.filter( (value, index) => {
>		return value != "a"; // Set(3) {"b", "c", "d"}
> });
>
> pair = pair.filter( (key, value, index) => {
>		return key != "a"; // Map(2) { 'b' => 2, 'c' => 3 }
> });
> ```