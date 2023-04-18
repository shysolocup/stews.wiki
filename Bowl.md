<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Bowl
> **Description:** A way to chain stews/soups together<br>
> **Arguments:** `...contents`<br>
> **Returns:** `[class Bowl]`<br>
> **Call:** new Bowl(content1 ... contextX);
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
> let list3 = new Soup( ["e", "f"] );
>
> let pair1 = new Stew( {"key0": "value0"} );
> let pair2 = new Soup( {"key1": "value1"} );
> let pair3 = new Soup( {"key2": "value2"} );
>
>
> let bowl = new Bowl(list1, list2, list3, pair1, pair2); 
> // it's long so I won't type it all it's a bowl with all of them in it
> ```