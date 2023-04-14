<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # from()
> **Description:** Another way to create a stew or soup from another variable<br>
> **Arguments:** `object`, `?splitter`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Calls:** 
> - Stew.from(object, ?splitter);
> - Soup.from(object, ?splitter);
> ```js
> const { Stew, Soup } = require('stews');
>
> let array = [1, 2, 3, 4];
> let string = "abc 123";
> let object = { "key": "value" };
> let number = 1234;
>
>
> Stew.from(array); 		// Set(4) { 1, 2, 3, 4 }
> Soup.from(array); 		// [1, 2, 3, 4]
>
> Stew.from(string); 		// Set(7) { "a", "b", "c", " ", "1", "2", "3" }
> Stew.from(string, ' '); 	// Set(2) { "abc", "123" }
> Soup.from(string); 		// ["a", "b", "c", " ", "1", "2", "3"]
> Soup.from(string, ' '); 	// ["abc", "123"]
>
> Stew.from(object);		// Map(1) { 'key' => "value" }
> Soup.from(object);		// [key: "value"]
>
> Stew.from(number); 		// Set(4) { 1, 2, 3, 4 }
> Soup.from(number); 		// [1, 2, 3, 4]
> ```