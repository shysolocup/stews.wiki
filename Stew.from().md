<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew.from()
> **Description:** Another way to create a stew from another variable<br>
> **Arguments:** `object`, `?splitter`<br>
> **Returns:** `[class Stew]`<br>
> **Call:** Stew.from(object, ?splitter);
> ```js
> const { Stew } = require('stews');
>
> let array = [1, 2, 3, 4];
> let string = "abc 123";
> let object = { "key": "value" };
>
> Stew.from(array); // [1, 2, 3, 4];
> Stew.from(string); // ["a", "b", "c", " ", "1", "2", "3"]
> Stew.from(string, ' '); // ["abc", "123"]
>
> Stew.from(object); // {key: "value"}
> ```