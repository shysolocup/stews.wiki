<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # slice()
> **Description:** returns selected entries as a new soup/stew <br>
> **Arguments:** `start`, `end`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.slice(start, end);
> ```js
> const { Stew, Soup } = require('stews');
>
> // because I barely rlly know how to use this correctly in the first place I got an example from w3schools
> // link here --> https://www.w3schools.com/jsref/jsref_slice_array.asp
>
> let list = new Stew( ["Banana", "Orange", "Lemon", "Apple", "Mango"] ); // ["Banana", "Orange", "Lemon", "Apple", "Mango"]
> let pair = new Stew( {"Banana": 0, "Orange": 1, "Lemon": 2, "Apple": 3, "Mango": 4} );
>
> list.slice(1, 3); // ["Orange", "Lemon"]
> pair.slice(1, 3); // {"Orange": 1, "Lemon": 2}
> ```