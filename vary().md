<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # vary()
> **Description:** Lets you make a function that varies depending on the type of the stew or soup<br>
> **Arguments:** `Object`<br>
> **Returns:** `Function`<br>
> **Call:** object.vary(Object);
> ```js
> const { Stew, Soup } = require('stews');
>
> new Stew.Function("test", function() {
> 	this.vary({
>			list() {
>				console.log(this.length);
>			},
>			pair() {
>				console.log(this.entries);
> 		}
> 	});
> });
>
> let list = new Stew( [1, 2, 3, 4] );
> list.test(); // 4
>
> let pair = new Stew( {key0: "value0", key1: "value1"} );
> pair.test(); // [ ['key0', "value0"], ["key1", "value1"] ]
> ```