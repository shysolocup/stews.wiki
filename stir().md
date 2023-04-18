<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # stir()
> **Description:** Merges the contents of a bowl into its [head](https://github.com/nuttmegg/stews/wiki/head)<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.stir()
> ```js
> const { Stew, Soup, Bowl } = require('stews');
>
> let stew = new Stew( ["a", "b"] );
> let soup = new Soup( ["c", "d"] );
>
> let stewBowl = new Bowl(stew, soup);
> let soupBowl = new Bowl(soup, stew);
>
> let stewMix = stewBowl.stir(); // Stew { insides: Set(4) { "a", "b", "c", "d"}, type: 'list' }
> let soupMix = soupBowl.stir(); // Soup { insides: ["c", "d", "a", "b"], type: 'list' }
> ```