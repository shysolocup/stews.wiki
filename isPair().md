<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # isPair()
> **Description:** Checks if a stew/soup is a pair type<br>
> **Aliases:** isObject(), isMap()<br>
> **Returns:** `Boolean`<br>
> **Call:** object.isPair()
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( Array );
> let pair = new Stew( Object );
>
> list.isPair(); // false
> list.isPair(); // true
> ```