<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Stews Vs Soups
Although they work about the same, stews and soups work differently mostly because of how they're constructed with different types:
> ### Stews
> Stews use sets and maps and thus DON'T allow duplicates:
> ```js
> const { Stew } = require('stews');
>
> new Stew( ["a", "a", "a"] ); // ['a']
> ```

> ### Soups
> Soups use arrays and objects and thus DO allow duplicates:
> ```js
> const { Soup } = require('stews');
>
> new Soup( ["a", "a", "a"] ); // ['a', 'a', 'a']
> ```