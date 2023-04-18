<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # put()
> **Description:** Adds a new stew/soup into the bowl's [contents](https://github.com/nuttmegg/stews/wiki/contents)<br>
> **Arguments:** `...contents`<br>
> **Call:** object.put(content1 ... contentX)
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let list1 = new Stew( ["a", "b"] );
> let list2 = new Soup( ["c", "d"] );
>
> let bowl = new Bowl(list1, list2);
>
> bowl.contents; // [ [Stew], [Soup] ]
> 
> let list3 = new Stew( ["e", "f"] );
> let list4 = new Soup( ["g", "h"] );
>
> bowl.put(list3, list4);
>
> bowl.contents; // [ [Stew], [Soup], [Stew], [Soup] ]
> ```