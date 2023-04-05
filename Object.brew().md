<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Object.brew()
> **Description:** Another way to create a stew from another variable [more info here](https://github.com/nuttmegg/stews/wiki/Stew)<br>
> **Arguments:** `?type`, `?splitter`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Call:** Object.brew(?type, ?splitter)
> ```js
> const { Stew } = require('stews');
>
> let array = [1, 2, 3, 4];
> let string = "abc 123";
> let object = { "key": "value" };
> let number = 1234;
>
> array.brew(); 			// Soup { insides: [1, 2, 3, 4], type: 'list' }
> array.brew(Soup); 		// Soup { insides: [1, 2, 3, 4], type: 'list' }
> array.brew(Stew); 		// Stew { insides: Set(4) { 1, 2, 3, 4 }, type: 'list' }
>
> string.brew(); 			// Soup { insides: ["a", "b", "c", " ", "1", "2", "3"], type: 'list' }
> string.brew(Soup); 		// Soup { insides: ["a", "b", "c", " ", "1", "2", "3"], type: 'list' }
> string.brew(Stew); 		// Stew { insides: Set(7) { "a", "b", "c", " ", "1", "2", "3" }, type: 'list' }
> string.brew(Soup, ' ');		// Soup { insides: ["abc", "123"], type: 'list' }
> string.brew(Stew, ' ');		// Stew { insides: Set(2) { "abc", "123" }, type: 'list' }
>
> object.brew(); 			// Soup { insides: {"key": "value"}, type: 'pair' }
> object.brew(Soup); 		// Soup { insides: {"key": "value"}, type: 'pair' }
> object.brew(Stew); 		// Stew { insides: Map(1) { "key" => "value" }, type: 'pair' }
>
> number.brew(); 			// Soup { insides: [1, 2, 3, 4], type: 'list' }
> number.brew(Soup); 		// Soup { insides: [1, 2, 3, 4], type: 'list' }
> number.brew(Stew); 		// Soup { insides: Set(4) { 1, 2, 3, 4 }, type: 'list' }
> ```