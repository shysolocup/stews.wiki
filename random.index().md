<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # random.index()
> **Description:** returns a random index in a string, array, object, set, map, stew or soup<br>
> **Arguments:** `object`, `?splitter`<br>
> **Returns:** `Number`<br>
> **Calls:** 
> ```js
> random.index(object, ?splitter)
> object.random.index();
> ```
> ```js
> const { Stew, Soup, random } = require('stews');
>
> let stew = new Stew( ["a", "b", "c"] );
> let soup = new Soup( ["a", "b", "c"] );
>
> random.index( ["a", "b", "c"] );
> random.index( new Set(["a", "b", "c"]) );
> random.index( {key0: "value0", key1: "value1", key2: "value2"} );
> random.index( new Map([ ["key0", "value0"], ["key1", "value1"], ["key2", "value2"] ]) );
> random.index( "abc 123", " " );
> random.index( "abc 123" );
> random.index( stew );
> random.index( soup );
>
> stew.random.index();
> soup.random.index();
> ```