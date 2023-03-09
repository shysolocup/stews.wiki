<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew.from()
> **Description:** Another way to create a stew from another variable [more info here](https://github.com/nuttmegg/stews/wiki/Stew)<br>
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
>
> Stew.from(array); 		// Set(4) { 1, 2, 3, 4 }
>
> Stew.from(string); 		// Set(7) { "a", "b", "c", " ", "1", "2", "3" }
> Stew.from(string, ' '); 	// Set(2) { "abc", "123" }
>
> Stew.from(object);		// Map(1) { 'key' => "value" }
> ```