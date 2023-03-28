<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # swig()
> **Description:** Checks through each entry to see if **ONLY ONE** of them meets a requirement. Less strict version of [chug()](https://github.com/nuttmegg/stews/wiki/chug())<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`, `Boolean`<br>
> **Aliases:** some()<br>
> **Calls:** 
> - object.swig( (key, value, index) => {});
> - object.swig( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> list.swig( (value, index) => {
>		return value == "a"; // true
>		return value == "e"; // false
> });
>
> pair.swig( (key, value, index) => {
>		return key == "a"; // true
>		return key == "d"; // false
> });
> ```