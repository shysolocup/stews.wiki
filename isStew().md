<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # isStew()
> **Description:** Checks if the stew/soup is a stew<br>
> **Returns:** `Boolean`<br>
> **Call:** object.isStew()
> ```js
> const { Stew, Soup } = require('stews');
>
> let stew = new Stew();
> let soup = new Soup();
>
> stew.isStew(); // true
> soup.isStew(); // false
> ```