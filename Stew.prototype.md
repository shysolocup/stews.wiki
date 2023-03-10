<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew.prototype
> **Description:** Lets you create custom stew methods for you to use in your code [more info here](https://www.w3schools.com/js/js_object_prototypes.asp)<br>
> **Call:** Stew.prototype
> ```js
> const { Stew } = require('stews');
>
> Stew.prototype.stir = function(type=null, joiner=null) {
>		return this.pour(type, joiner);
> };
>
>
> let stew = new Stew( [1, 2, 3, 4] );
>
>
> stew.stir(); // [1, 2, 3, 4]
> stew.stir(Set); // Set(4) { 1, 2, 3, 4 }
> ```