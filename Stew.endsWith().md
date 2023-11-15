checks if it ends with stuff<br>
type: `Function`

arguments:
> - ?values `Any`<br>
> list of values (array or arguments) to check for<br><br>
> if one of them is true it'll return true

<br>

<table>
<tr>
<td> <b>list:</b> </td> <td> <b>pair:</b> </td>
</tr>
<tr>
<td>

```js
const { Stew } = require('stews');


let arr = new Stew([ "abc", "def" ]);


// false because it doesn't end with that
console.log(arr.endsWith("de"));


// true because it does end with one of them
console.log(arr.endsWith("de", "def"));
```

</td>
<td>

```js
const { Stew } = require('stews');


let obj = new Stew({ key1: "abc", key2: "def" });


// false because it doesn't end with that
console.log(obj.endsWith("de"));


// true because it does end with that
console.log(obj.endsWith("de", "def"));
```

</td>
<tr>
<td>

```js
false
true
```

</td>
<td>

```js
false
true
```

</td>
</table>

### [source](https://github.com/paishee/stews/blob/main/src/Stew/functions/endsWith.js)

<br> <h1> [🢀 Back](https://github.com/paishee/stews/wiki/Stew-methods) </h1>