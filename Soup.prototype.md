<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Soup.prototype
> **Description:** Lets you create custom soup methods for you to use in your code [more info here](https://www.w3schools.com/js/js_object_prototypes.asp)<br>
> **Call:** Soup.prototype
> ```js
> const { Soup } = require('stews');
>
> Soup.prototype.stir = function(type=null, joiner=null) {
>		return this.pour(type, joiner);
> };
>
>
> let soup = new Soup( [1, 2, 3, 4] );
>
>
> soup.stir(); // [1, 2, 3, 4]
> soup.stir(Set); // Set(4) { 1, 2, 3, 4 }
> ```