<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # filterBy()
> **Description:** same as [filter](https://github.com/nuttmegg/stews/wiki/filter()) but it lets you filter a stew/soup with another object<br>
> **Returns:** `Stew/Soup`<br>
> **Aliases:** filterWith()<br>
> **Calls:** 
> - object.filterBy(object, (key, value, index) => {});
> - object.filterBy(object, (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> let list1 = new Stew( ["a", "b", "c"] );
> let list2 = new Stew( ["d", "e", "f"] );
>
> let pair1 = new Stew( {"a": 1, "b": 2, "c": 3} );
> let pair2 = new Stew( {"d": 4, "e": 5, "f": 6} );
>
> list1 = list1.filterBy(list2, (value, index) => {
>		return value != "d"; // Set(3) {"b", "c"}
> });
>
> pair1 = pair1.filterBy(pair2, (key, value, index) => {
>		return key != "d"; // Map(2) { 'b' => 2, 'c' => 3 }
> });
> ```