<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # isList()
> **Description:** Checks if a stew/soup is a list type<br>
> **Aliases:** isArray(), isSet()<br>
> **Returns:** `Boolean`<br>
> **Call:** object.isList()
> ```js
> const { Stew, Soup } = require('stews');
>
> // it works the same way for soups to save time I won't do both
> let list = new Stew( Array );
> let pair = new Stew( Object );
>
> list.isList(); // true
> list.isList(); // false
> ```