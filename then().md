<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # then()
> **Description:** filters then lets you run a second function for each result that<br>
> **Returns:** `None`<br>
> **Calls:** 
> - object.then( (key, value, index) => {}, (value, index) => {});
> - object.then( (value, index) => {}, (value, index) => {});
> ```js
> const { Stew, Soup } = require('stews');
>
> let list = new Stew( ["a", "b", "c", "d"] );
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} );
>
> pair = pair.filter( (value, index) => { return value != "a"; }, (value, index) => { console.log(value, index); } ); // a 0
>
> pair = pair.filter( (key, value, index) => { return key != "a"; }, (key, value, index) => { console.log(key, value, index); } ); // a 1 0
> ```