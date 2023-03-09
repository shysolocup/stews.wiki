<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Adding Information
*Most of these also work for soups*<br><br>
Information can be added to stews in two ways:
> ### Pushing
> Pushing adds a new entry to the end of the stew<br>
> Aliases are add()
> ```js
> const object = new Stew( {"a": 1} );
> const array = new Stew( ["a", "b"] );
>
> object.push("b", 2); // {'a': 1, 'b': 2}
> array.push("c"); // ["a", "b", "c"]
> ```

> ### Pulling
> Pulling adds a new entry to the start of the stew<br>
> Aliases are unshift()
> ```js
> const object = new Stew( {"b": 2} );
> const array = new Stew( ["b", "c"] );
>
> object.pull("a", 1); // {'a': 1, 'b': 2}
> array.pull("a"); // ["a", "b", "c"]
> ```

> ### Setting
> Setting changes or adds an entry in the stew<br>
> ```js
> const object = new Stew( {"a": 2} );
> const array = new Stew( ["r", "b", "c"] );
>
> object.set("a", 1); // {'a': 1}
> object.set(0, 1) // {'a': 1}
>
> object["a"] = 1; // {'a': 1}
> object[0] = 1; // {'a': 1}
> object.a = 1; // {'a': 1}
>
> array.set("r", "a"); // ["a", "b", "c"]
> array.set(0, "a"); // ["a", "b", "c"]
> // all of the ones with object work here too
> ```