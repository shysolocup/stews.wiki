content inside of the stew<br>
type: `Set` or `Map`

<table>
<tr>
<td> <b>list:</b> </td>
</tr>
<tr>
<td>

```js
const { Stew } = require('stews');


let arr = new Stew([ 1, 2, 3 ]);


console.log(arr.insides); // Set(3) { 1, 2, 3 }
```

</td>
<tr>
<td> <b>pair:</b> </td>
<tr>
<td>

```js
const { Stew } = require('stews');


let obj = new Stew({ key1: "val1", key2: "val2" });


console.log(obj.insides); // Map(2) { key1 => "val1", key2 => "val2" }
```

</td>
<tr>
</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paigeroid/stews/wiki/Stew:properties) </h1>