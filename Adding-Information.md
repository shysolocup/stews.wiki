<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Adding Information
Information can be added to regos using Pushes<br>
Aliases are add() and set()
```js
const object = new Rego( {"a": 1} );
const array = new Rego( ["a", "b"] );

object.push("b", 2); // {'a': 1, 'b': 2}
array.push("c"); // ["a", "b", "c"]
```