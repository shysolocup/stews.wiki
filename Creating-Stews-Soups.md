<div align="center" text-align="center">
<h1><u> Stews Documentation </u></h1>
</div>
<br>

## Creating Stews/Soups
When created, stews and  default to sets if nothing is given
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

## Stew & Soup Parameters
Stews and soups are created under different guidelines depending on what is given, they take arrays, objects, maps and sets<br>
For stews objects are made into maps and arrays are made into sets<br>
For soups maps are made into objects and sets are made into arrays
```js
new Stew( {"a": 1, "b": 2} ); // object is turned into a map
new Stew( [1, 2, 3, 4] ); // array is turned into a set
// sets and maps stay the same if given

new Soup( new Map([ ["a", 1], ["b", 2] ]) ); // map is turned into an object
new Soup( new Set([1, 2, 3, 4]) ); // set is turned into an array
```