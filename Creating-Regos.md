<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Creating Regos
When created, regos default to sets if nothing is given
```js
const { Rego } = require('rego');

const rego = new Rego();
```
<br>

## Rego Parameters
Regos are created under different guidelines depending on what is given, they take arrays, objects, maps and sets<br>
Objects and maps are made into maps and arrays and sets are made into sets
```js
new Rego([ 1, 2, 3, 4 ]); // array
new Rego({ "a": 1, "b": 2, "c": 3 }); // object
// it works for sets and maps too I won't show them tho
```