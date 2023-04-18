<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # take()
> **Description:** Removes a stew/soup from the bowl's [contents](https://github.com/nuttmegg/stews/wiki/contents)<br>
> **Arguments:** `...indexes`<br>
> **Call:** object.take(index1 ... indexX)
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
> let list3 = new Stew( ["e", "f"] );
> let list4 = new Soup( ["g", "h"] );
>
> let bowl = new Bowl(list1, list2, list3, list4); 
>
> bowl.content; // [ [Stew], [Soup], [Stew], [Soup] ]
> 
> bowl.take(1, 3); // remove the contents at indexes 1 and 3
>
> bowl.content; // [ [Stew], [Stew] ]
> ```