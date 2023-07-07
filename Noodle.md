<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Noodle
> **Description:** Noodles are built off of strings to allow for more functionality and better use of stew/soup functions in strings<br>
> **Arguments:** `?object`, `?joiner`<br>
> **Returns:** `[class Noodle]`<br>
> **Call:** new Noodle(?object, ?joiner);
> ```js
> const { Noodle } = require('stews');
>
> // string
> new Noodle();					// Noodle { contents: '' }>
> new Noodle( "abc 123" ); 			// Noodle { contents: 'abc 123' }
>
> // number
> new Noodle( 1234 ); 				// Noodle { contents: '1234' }
>
> // list
> new Noodle( ["abc", "123"] ); 			// Noodle( contents: 'abc,123' ) 
> new Noodle( ["abc", "123"], " " ); 			// Noodle( contents: 'abc 123' ) 
> new Noodle( ["abc", "123"], ", " ); 			// Noodle( contents: 'abc, 123' ) 
>