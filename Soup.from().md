<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Soup.from()
> **Description:** Another way to create a soup from another variable [more info here](https://github.com/nuttmegg/stews/wiki/Soup)<br>
> **Arguments:** `object`, `?splitter`<br>
> **Returns:** `[class Soup]`<br>
> **Call:** Soup.from(object, ?splitter);
> ```js
> const { Soup } = require('stews');
>
> let array = [1, 2, 3, 4];
> let string = "abc 123";
> let object = { "key": "value" };
>
>
> Soup.from(array); 		// [1, 2, 3, 4]
>
> Soup.from(string); 		// ["a", "b", "c", " ", "1", "2", "3"]
> Soup.from(string, ' '); 	// ["abc", "123"]
>
> Soup.from(object);		// {key: "value"}
> ```