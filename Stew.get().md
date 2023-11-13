gets an entry by index or key<br>
type: `Function`

<br>

<table>
<tr>
<td> <b>list:</b> </td> <td> <b>pair:</b> </td>
</tr>
<tr>
<td>

```js
const { Stew } = require('stews');

let arr = new Stew([ "a", "b" ]);

console.log(arr.get("a")); // "a"
console.log(arr.get(0)); // "a"
```

</td>
<td>

```js
const { Stew } = require('stews');

let obj = new Stew([ key1: "val1", key2: "val3" ]);
let copy = obj.copy();

obj[1] = "val2";

console.log(obj);
console.log(copy);
```

</td>
<tr>
<td>

```js
"a" // get by key
"a" // get by index
```

</td>
<td>

```js
Stew(2) { key1: "val1", key2: "val2" } // original
Stew(2) { key1: "val1", key2: "val3" } // copy
```

</td>
</table>

### [source](https://github.com/paishee/stews/blob/main/src/Stew/functions/copy.js)

<br> <h1> [🢀 Back](https://github.com/paishee/stews/wiki/Stew-methods) </h1>