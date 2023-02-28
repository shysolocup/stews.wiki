<div align="center" text-align="center">
<h1><u> Stews Documentation </u></h1>
</div>
<br>

## Using Information
*Most of these also work for soups*<br><br>
Using gathered information lets you do a lot more than the usual arrays objects etc
> ### Length
> Length returns a number of how many entries there are in a stew<br>
> It also has the alias size
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
>
> object.length; // 2
> array.length // 4
> ```

> ### IndexOf
> IndexOf finds and returns the index of a key
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew(["a", "b", "c", "d"]);
>
> object.indexOf("b"); // 1
> array.indexOf("c") // 2
> ```

> ### Joining
> Joining is just converting it into a string<br>
> it has an optional joiner which defaults to ","
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
>
> object.joinKeys(", "); // "a, b"
> object.joinValues(", "); // "1, 2"
>
> array.join(", "); // "1, 2, 3, 4"
> ```

> ### ToString
> ToString is essentially just to turn things into a string
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
>
> object.toString(); // "a,1,b,2"
> array.toString(); // "1,2,3,4"
> ```

> ### Includes
> Checks if a stew has a key<br>
> Aliases are has() and contains()
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew(["a", "b", "c", "d"]);
>
> object.includes("a"); // true
> object.includes("c"); // false
>
> array.includes("c"); // true
> array.includes("e"); // false
> ```

> ### Filtering
> Filter lets you filter (duh) out things you don't want<br>
> Filtering maps/objects has a key, a value, and an index<br>
> ```js
> let object = new Stew({ "a": 1, "b": 2});
> let array = new Stew([ 1, 2, 3, 4 ]);
>
> object = object.filter( (entry) => {
>	return entry.key != "a" // {'b': 2}
> });
>
> array = array.filter( (entry, index) => {
>	return entry != 4 // [1, 2, 3]
> });
> ``` 

> ### JSON Stringify and Parse
> Stringify and parse are used for JSON stuff so it's included here too
> If it isn't obvious it only works for objects
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
>
> object.stringify(); // "{'a':1,'b':2}"
> ```