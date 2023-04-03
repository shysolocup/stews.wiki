<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # random
> **Description:** A built in randomizer class that works for all of the main data types (strings, arrays, objects, sets, maps, stews and soups)<br>
> **Returns:** `[Object random]`<br>
> **Calls:** 
> ```js
> const { random } = require('stews');
>
> random
> object.random
> ```
> ```js
> const { Stew, Soup, random } = require('stews');
>
> let stew = new Stew( ["a", "b", "c"] );
> let soup = new Soup( ["a", "b", "c"] );
>
> random.int(1, 5);
>
> random.choice( ["a", "b", "c"] );
> random.choice( new Set(["a", "b", "c"]) );
> random.choice( {key0: "value0", key1: "value1", key2: "value2"} );
> random.choice( new Map([ ["key0", "value0"], ["key1", "value1"], ["key2", "value2"] ]) );
> random.choice( "abc 123", " " );
> random.choice( "abc 123" );
> random.choice( stew );
> random.choice( soup );
>
> stew.random.choice();
> soup.random.choice();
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