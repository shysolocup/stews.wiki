<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # random.choice()
> **Description:** returns a random entry in a string, array, object, set, map, stew or soup<br>
> **Arguments:** `object`, `?splitter`<br>
> **Returns:** `entry`<br>
> **Calls:** 
> ```js
> random.choice(object, ?splitter);
> object.random.choice();
> ```
> ```js
> const { Stew, Soup, random } = require('stews');
>
> let stew = new Stew( ["a", "b", "c"] );
> let soup = new Soup( ["a", "b", "c"] );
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
> ```