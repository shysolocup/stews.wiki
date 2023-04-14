<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew
> **Description:** Stews are built from sets and maps and don't allow duplicates in lists<br>
> **Arguments:** `?object`, `?splitter`<br>
> **Returns:** `[class Stew]`<br>
> **Call:** new Stew(?object, ?splitter);
> ```js
> const { Stew } = require('stews');
>
> // list
> new Stew();					// Stew { insides: Set(0) {}, type: 'list' }
> new Stew( [1, 2, 3, 4] ); 			// Stew { insides: Set(4) { 1, 2, 3, 4 }, type: 'list' }
> new Stew( new Set([1, 2, 3, 4]) );		// Stew { insides: Set(4) { 1, 2, 3, 4 }, type: 'list' }
> new Stew( Array );				// Stew { insides: Set(0) {}, type: 'list' }
> new Stew( Set );				// Stew { insides: Set(0) {}, type: 'list' }
>
> // string
> new Stew( "abc 123" ); 				// Stew { insides: Set(7) { 'a', 'b', 'c', ' ', '1', '2', '3' }, type: 'list' }
> new Stew( "abc 123", ' ' ); 			// Stew { insides: Set(2) { 'abc', '123' }, type: 'list' }
>
> // number
> new Stew( 1234 ); 				// Stew { insides: Set(4) { 1, 2, 3, 4 }, type: 'list' }
>
> // pair
> new Stew( {"key": "value"} ); 			// Stew { insides: Map(1) { 'key' => 'value' }, type: 'pair' }
> new Stew( new Map([ ["key", "value"] ]) ); 	// Stew { insides: Map(1) { 'key' => 'value' }, type: 'pair' }
> new Stew( Object );				// Stew { insides: Map(0) {}, type: 'pair' }
> new Stew( Map );				// Stew { insides: Map(0) {}, type: 'pair' }