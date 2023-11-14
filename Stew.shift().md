removes the first entry<br>
type: `Function`

alt names:
- unpull()

<br>

arguments:
> - ?offset `Number`<br>
> optional offset from the first index

<br>

<table>
<tr>
<td> <b>list:</b> </td> <td> <b>pair:</b> </td>
</tr>
<tr>
<td>

```js
const { Stew } = require('stews');


let arr = new Stew([ "d", "a", "e", "b", "c" ]);


arr.shift(); // removes "d"
arr.shift(1); // removes "e"


console.log(arr);
```

</td>
<td>

```js
const { Stew } = require('stews');


let obj = new Stew({ d: 4, a: 1, e: 5, b: 2, c: 3 });


obj.shift(); // removes d
obj.shift(1); // removes e


console.log(obj);
```

</td>
<tr>
<td>

```js
Stew(3) [ "a", "b", "c" ]
```

</td>
<td>

```js
Stew(3) { a: 1, b: 2, c: 3 }
```

</td>
</table>

### [source](https://github.com/paishee/stews/blob/main/src/Stew/functions/pop.js)

<br> <h1> [🢀 Back](https://github.com/paishee/stews/wiki/Stew-methods) </h1>