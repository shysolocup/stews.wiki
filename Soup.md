<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Soup
> **Description:** Soups are built from arrays and objects and do allow duplicates in lists<br>
> **Arguments:** `?object`, `?splitter`<br>
> **Returns:** `[class Soup]`<br>
> **Call:** new Soup(?object, ?splitter);
> ```js
> const { Soup } = require('stews');
>
> // list
> new Soup();					// Soup { insides: [], type: 'list' }
> new Soup( [1, 2, 3, 4] ); 			// Soup { insides: [1, 2, 3, 4], type: 'list' }
> new Soup( new Set([1, 2, 3, 4]) );		// Soup { insides: [1, 2, 3, 4], type: 'list' }
> new Soup( Array );				// Soup { insides: [], type: 'list' }
> new Soup( Set );				// Soup { insides: [], type: 'list' }
>
> // string
> new Soup( "abc 123" ); 				// Soup { insides: ['a', 'b', 'c', ' ', '1', '2', '3'], type: 'list' }
> new Soup( "abc 123", ' ' ); 			// Soup { insides: ['abc', '123'], type: 'list' }
>
> // number
> new Soup( 1234 ); 				// Soup { insides: [1, 2, 3, 4], type: 'list' }
>
> // pair
> new Soup( {"key": "value"} ); 			// Soup { insides: {key: 'value'}, type: 'pair' }
> new Soup( new Map([ ["key", "value"] ]) ); 	// Soup { insides: {key: 'value'}, type: 'pair' }
> new Soup( Object );				// Soup { insides: {}, type: 'pair' }
> new Soup( Map );				// Soup { insides: {}, type: 'pair' }