<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Removing Information
*Most of these also work for soups*<br><br>
There are a few ways to remove information from stews:
> ### Delete
> Delete is probably the simplest one since it just deletes a given entry (key or index)<br>
> Has the aliases remove()
> ```js
> const object = new Stew( {"a": 1, "b": 2, "c": 3} );
> const array = new Stew( ["a", "b", "c", "d"] );
>
> object.delete(1); // {'a': 1, 'c': 3}
> array.delete("b"); // ['a', 'c', 'd']
>
> // or
>
> delete object[1]; // {'a': 1, 'c': 3}
> delete object["c"]; // {'a': 1, 'c': 3}
> delete object.c; // {'a': 1, 'c': 3}
> // all of those work for arrays too
> ```

> ### Pop
> Pop deletes an entry at the back of the stew
> ```js
> const object = new Stew( {"a": 1, "b": 2, "c": 3} );
> const array = new Stew( ["a", "b", "c", "d"] );
>
> object.pop(); // {'a': 1, 'b': 2}
> array.pop(); // ['a', 'b', 'c']
> ```

> ### Shift
> Shift deletes an entry at the front of the stew
> ```js
> const object = new Stew( {"a": 1, "b": 2, "c": 3} );
> const array = new Stew( ["a", "b", "c", "d"] );
>
> object.shift(); // {'b': 2, 'c': 3}
> array.shift(); // ['b', 'c', 'd']
> ```

> ### Clear
> Clear deletes everything in a stew
> ```js
> const object = new Stew( {"a": 1, "b": 2, "c": 3} );
> const array = new Stew( ["a", "b", "c", "d"] );
>
> object.clear(); // {}
> array.clear(); // []
> ```