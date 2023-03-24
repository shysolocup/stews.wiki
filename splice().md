<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # splice()
> **Description:** Adds, removes, and or overwrites entries in a stew/soup<br>
> **Arguments:** `index`, `amount`, `?replacements...`<br>
> **Returns:** `None`<br>
> **Call:** object.splice(index, amount, ?replacement1 ... replacementX);
> ```js
> const { Stew, Soup } = require('stews');
>
> // because I barely rlly know how to use this correctly in the first place I got an example from w3schools
> // link here --> https://www.w3schools.com/jsref/jsref_splice.asp
>
> let list = new Stew( ["Banana", "Orange", "Apple", "Mango"] );
> let pair = new Stew( {"Banana": 0, "Orange": 1, "Apple": 2, "Mango": 3} );
> 
> list.splice(2, 0, "Lemon", "Kiwi"); // ["Banana", "Orange", "Lemon", "Kiwi", "Apple", "Mango"]
> pair.splice(2, 0, {"Lemon": 2, "Kiwi": 3}); // {"Banana": 0, "Orange": 1, "Lemon": 2, "Kiwi": 3, "Apple": 2, "Mango": 3}
>
> list.splice(2, 2); // ["Banana", "Orange"]
> pair.splice(2, 2); // {"Banana": 0, "Orange": 1}
> ```