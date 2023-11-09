Stews are built off of [Sets](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) and [Maps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) so they **DON'T** allow duplicate entries
<br>

they work with most types like Arrays, Objects, Sets, Maps, etc<br>
type: `AeplClass`

<br>

arguments:
- object `Any`: object to be converted into 
- splitter `String`

| <h3>[source](https://github.com/paigeroid/stews/tree/main/src/Stew)<h3> | <h3>[properties](https://github.com/paigeroid/stews/wiki/Stew:properties)</h3> | <h3>[methods](https://github.com/paigeroid/stews/wiki/Stew:methods)</h3> |
| - | - | - |

<br>

```js
const { Stew } = require('stews');


// list
new Stew([ "a", "b", "c" ]); // Stew(3) [ "a", "b", "c" ]


// pair
new Stew({ key1: "val1", key2: "val2" }); // Stew(2) { key1: "val1", key2: "val2" }
```

<br> <h1> [🢀 Back](https://github.com/paigeroid/noscord.js/wiki) </h1>