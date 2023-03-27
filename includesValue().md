<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # includesValue()
> **Description:** Checks if a stew/soup has one value or more values<br>
> **Aliases:** hasValue(), containsValue(), includesValues(), hasValues(), containsValues()<br>
> **Arguments:** `entry... || Array`(value)<br>
> **Returns:** `Boolean`<br>
> **Call:** object.includesValue(entry1 ... entryX || Array)
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"key0": "value0", "key1": "value1"} );
>
> list.includesValue("a"); // true
> list.includesValue("e"); // false
>
> list.includesValues("e", "a"); // true
> list.includesValues("e", "f"); // false
>
> pair.includesValue("value0"); // true
> pair.includesValue("value2"); // false
>
> pair.includesValues("value2", "value0"); // true
> pair.includesValues("value2", "value3"); // false
> ```