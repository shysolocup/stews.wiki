<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # prototype
> **Description:** Lets you create custom stew and soup methods for you to use in your code [more info here](https://www.w3schools.com/js/js_object_prototypes.asp)<br>
> **Calls:** 
> - Stew.prototype
> - Soup.prototype
> ```js
> const { Stew, Soup } = require('stews');
> 
> Stew.prototype.multiPush = function(/**/) {
>     Array.from(arguments).forEach( (value) => { this.push(value); });
> };
> 
> Soup.prototype.multiPush = function(/**/) {
>     Array.from(arguments).forEach( (value) => { this.push(value); });
> };
> 
> let stew = new Stew( [1, 2] );
> let soup = new Soup( [1, 2] );
> 
> stew.multiPush(3, 4); // [1, 2, 3, 4]
> soup.multiPush(3, 4); // [1, 2, 3, 4]
> ```