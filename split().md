<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # split()
> **Description:** separates at a character in a value if it's a string<br>
> **Arguments:** `...?separators || Array`<br>
> **Returns:** `Stew/Soup`<br>
> **Call:** object.split(...?separators || Array);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["Hello World"] );
> let pair = new Stew( {text: "Hello World"} );
>
> list.split(""); // ["H", "e", "l", "l", "o", " ", "W", "o", "r", "l", "d"]
> list.split(" "); // ["Hello", "World"]
> list.split("Hello"); // [" World"]
> list.split("World"); // ["Hello "]
> list.split(" ", "Hello"); // ["World"]
> list.split(" ", "World"); // ["Hello"]
>
> pair.split(""); // {text: ["H", "e", "l", "l", "o", " ", "W", "o", "r", "l", "d"]}
> pair.split(" "); // {text: ["Hello", "World"]}
> pair.split("Hello"); // {text: [" World"]}
> pair.split("World"); // {text: ["Hello "]}
> pair.split(" ", "Hello"); // {text: ["World"]}
> pair.split(" ", "World"); // {text: ["Hello"]}
> ```