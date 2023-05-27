<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # sortBy()
> **Description:** Sorts each entry of a stew/soup<br>
> **Arguments:** `object`, `?compareFunction`<br>
> **Returns:** `Stew/Soup`<br>
> **Calls:** 
> - object.sortBy(object);
> - object.sortBy(object, (a, b) => {} );
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let thing = new Stew({
>     "user1": 5,
>     "user2": 50,
>     "user3": 10
> });
> 
>
> thing.sortBy(thing.values); // { 'user1': 5, 'user3': 10, 'user2': 50 }
>
> thing.sortBy(thing.values, (a, b) => { return b - a } ); // { 'user2': 50, 'user3': 10, 'user1': 5 } 
> ```