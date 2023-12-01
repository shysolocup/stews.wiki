merges the soup with other objects<br>
type: `Function`

arguments:
> - ?mergers `Any`<br>
> list of objects (array or arguments) to merge with

<br>

<table>
<tr>
<td> <b>list:</b> </td> <td> <b>pair:</b> </td>
</tr>
<tr>
<td>

```js
const { Soup } = require('stews');


let arr1 = new Soup([ "a", "b" ]);
let arr2 = new Soup([ "c", "d" ]);
let arr3 = new Soup([ "e", "f" ]);

// true because it does end with one of them
console.log(arr1.merge(arr2, arr3));
```

</td>
<td>

```js
const { Soup } = require('stews');


let obj = new Soup({ abc: 0, def: 1 });


// false because it doesn't end with that
console.log(obj.endsWith("de"));


// true because it does end with it
console.log(obj.endsWith("def"));


// true because it does end with that
console.log(obj.endsWith("de", "def"));
```

</td>
<tr>
<td>

```js
Soup(6) [ "a", "b", "c", "d", "e", "f" ]
```

</td>
<td>

```js
false
true
true
```

</td>
</table>

### [source](https://github.com/paishee/stews/blob/main/src/Soup/functions/merge.js)

<br> <h1> [🢀 Back](https://github.com/paishee/stews/wiki/Soup-methods) </h1>