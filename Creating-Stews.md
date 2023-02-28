<div align="center" text-align="center">
<h1><u> Stews Documentation </u></h1>
</div>
<br>

## Creating Stews
When created, stews default to sets if nothing is given
```js
const { Stew } = require('stews');

const stew = new Stew();
```
If you want to make a blank stew with a certain type you can do this:
```js
const stew = new Stew('map'); // blank map or object stew

const stew = new Stew('set'); // blank set or array stew
```
<br>

## Stew Parameters
Stews are created under different guidelines depending on what is given, they take arrays, objects, maps and sets<br>
Objects and maps are made into maps and arrays and sets are made into sets
```js
new Stew([ 1, 2, 3, 4 ]); // array
new Stew({ "a": 1, "b": 2, "c": 3 }); // object
// it works for sets and maps too I won't show them tho
```