<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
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
> object = object.filter( (key, value, index) => {
>	return key != "a" // {'b': 2}
> });
>
> array = array.filter( (value, index) => {
>	return value != 4 // [1, 2, 3]
> });
> ``` 

> ### Mapping
> Map lets you apply something to every entry<br>
> On maps/objects it only applies to values
> ```js
> let object = new Stew({ "a": 1, "b": 2});
> let array = new Stew([ 1, 2, 3, 4 ]);
>
> object = object.map( (value) => {
>	return value * 10; // {'a': 10, 'b': 20}
> });
>
> array = array.map( (value) => {
>	return value * 10 // [10, 20, 30, 40]
> });
> ``` 

> ### Swigging
> Swig lets you use a function go through every entry and check for something<br>
> Alias some()
> ```js
> let object = new Stew({ "a": 1, "b": 2});
> let array = new Stew([ 1, 2, 3, 4 ]);
>
> object.swig( (key, value, index) => {
>	return key == "a"; // true
>	return key == "c"; // false
> });
>
> array.swig( (value) => {
>	return value == 1 // true
>	return value == 5 // false
> });
> ``` 

> ### Sorting
> Sorting sorts the entries<br>
> Sorting writes over the current stew
> ```js
> let object = new Stew({ "b": 2, "a": 1});
> let array = new Stew([ 4, 3, 1, 2 ]);
>
> object.sort(); // {'a': 1, 'b': 2}
>
> array.sort(); // [1, 2, 3, 4]
>
> array.sort( (a, b) => { return b - a; }); // [4, 3, 2, 1] 
> ``` 

> ### Reversing
> Reversing flips all the entries<br>
> Reversing writes over the current stew<br>
> Alias flip()
> ```js
> let object = new Stew({ "a": 1, "b": 2});
> let array = new Stew([ 1, 2, 3, 4 ]);
>
> object.reverse(); // {'b': 2, 'a': 1}
>
> array.reverse(); // [4, 3, 2, 1]
> ``` 

> ### JSON Stringify
> Stringify changes things into a string but better than toString() because it has indent and stuff
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
>
> object.stringify(); // "{'a':1,'b':2}"
> ```