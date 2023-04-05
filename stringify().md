<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # stringify()
> **Description:** turns a stew/soup into a string but better<br>
> **Arguments:** `?replacer`, `?indent`<br>
> **Returns:** `String`<br>
> **Call:** object.stringify(?replacer, ?indent);
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] ); // Set(4) { "a", "b", "c", "d" }
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> list.stringify(); // '[a,b,c,d]'
> pair.stringify(); // '{"a":1,"b":2,"c":3}'
>
> list.stringify(null, 4); 
> /*
>
> [
>		"a",
>		"b",
>		"c",
>		"d"
> ]
>
> */
>
> pair.stringify(null, 4);
> /*
>
> {
>		"a": 1,
>		"b": 2,
>		"c": 3
> }
>
> */
>
>
> JSON.stringify(list); // {"0":"a","1":"b","2":"c","3":"d"}
>
> JSON.stringify(pair); // {"a":1,"b":2,"c":3}
>
>
> ```