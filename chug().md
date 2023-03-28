<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # chug()
> **Description:** Checks through each entry to see if **ALL** of them meet a requirement. Stricter version of [swig()](https://github.com/nuttmegg/stews/wiki/swig())<br>
> **Returns:** `Object(key, value, index) || Object(value, index)`, `Boolean`<br>
> **Aliases:** every()<br>
> **Calls:** 
> - object.chug( (key, value, index) => {});
> - object.chug( (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> let list1 = new Soup( ["a", "b"] );
> let list2 = new Soup( ["a", "a"] );
>
> list1.swig( (value, index) => { return value == "a"; }); // true
> list1.chug( (value, index) => { return value == "a"; }); // false
>
> list2.swig( (value, index) => { return value == "a"; }); // true
> list2.chug( (value, index) => { return value == "a"; }); // true
> ```