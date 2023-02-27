<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Adding Information
Information can be added to regos in two ways:
> ### Pushing
> Pushing adds a new entry to the end of the rego<br>
> Aliases are add() and set()
> ```js
> const object = new Rego( {"a": 1} );
> const array = new Rego( ["a", "b"] );
>
> object.push("b", 2); // {'a': 1, 'b': 2}
> array.push("c"); // ["a", "b", "c"]
> ```

> ### Pulling
> Pulling adds a new entry to the start of the rego<br>
> Aliases are unshift()
> ```js
> const object = new Rego( {"b": 2} );
> const array = new Rego( ["b", "c"] );
>
> object.pull("a", 1); // {'a': 1, 'b': 2}
> array.pull("a"); // ["a", "b", "c"]
> ```