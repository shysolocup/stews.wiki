<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Deleting Information
There are a few ways to delete information from regos:
> ### Delete
> Delete is probably the simplest one since it just deletes a given entry (key or index)<br>
> Has the aliases remove()
> ```js
> const object = new Rego( {"a": 1, "b": 2, "c": 3} );
> const array = new Rego( ["a", "b", "c", "d"] );
>
> object.delete(1); // {'a': 1, 'c': 3}
> array.delete("b"); // ['a', 'c', 'd']
> ```

> ### Pop
> Pop deletes an entry at the back of the rego
> ```js
> const object = new Rego( {"a": 1, "b": 2, "c": 3} );
> const array = new Rego( ["a", "b", "c", "d"] );
>
> object.pop(); // {'a': 1, 'b': 2}
> array.pop(); // ['a', 'b', 'c']
> ```

> ### Shift
> Shift deletes an entry at the front of the rego
> ```js
> const object = new Rego( {"a": 1, "b": 2, "c": 3} );
> const array = new Rego( ["a", "b", "c", "d"] );
>
> object.shift(); // {'b': 2, 'c': 3}
> array.shift(); // ['b', 'c', 'd']
> ```

> ### Clear
> Clear deletes everything in a rego
> ```js
> const object = new Rego( {"a": 1, "b": 2, "c": 3} );
> const array = new Rego( ["a", "b", "c", "d"] );
>
> object.clear(); // {}
> array.clear(); // []
> ```