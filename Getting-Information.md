<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Getting Information
*Most of these also work for soups*<br><br>
Information can be gathered from stews using a few methods:
> ### Key and Index
> Using the key or the index you can get info
>```js
> const object = new Stew( {"a": 1, "b": 2, "c": 3} );
> const list = new Stew( ["a", "b", "c"] );
>
> object[0]; // 1
> object["a"]; // 1
> object.a; // 1
> object[1]; // 2
> object.b; // 2
>
> list[0]; // "a"
> list[1]; // "c"
> list.a; // "a"
> ```

> ### Fetch:
> Fetch takes an entry (either key or index) and returns info depending on what type the stew is<br>
> Fetch has the aliases get() and find()
> ```js
> const stew = new Stew({ "a": 1, "b": 2 });
> 
> stew.fetch("b"); // 2
> stew.fetch(1); // same as the one above ^
> ```

> ### Keys Values and Entries:
> Keys values and entries return an array of stuff
> ```js
> const stew = new Stew({ "a": 1, "b": 2 });
> 
> stew.keys; // ['a', 'b']
> stew.values; // [1, 2]
> stew.entries; // [ ['a', 1], ['b', 2] ]
> ```

> ### Pour List and Pair:
> Pour returns either the cooresponding type or a given type without having to use list or pair<br>
> List returns an array while pair returns an object<br>
> Pair only works on objects and maps<br><br>
> Pour also has the alias merge()
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
>
> object.pour(); // { a: 1, b: 2 }
> object.pour(Array); // [ ["a", 1], ["b", 2] ]
> object.pour(Map); // Map(2) { 'a' => 1, 'b' => 2 }
>
> object.list(); // [ ['a', 1], ['b', 2] ]
> object.pair(); // { a: 1, b: 2 }
> ```
> ```js
> const array = new Stew([1, 2, 3, 4]);
>
> array.pour(); // [1, 2, 3, 4]
> array.pour(Set); // Set(4) { 1, 2, 3, 4 }
> array.pour(String); // "1234"
> array.pour(String, ' '); // "1 2 3 4"
>
> array.list(); // [1, 2, 3, 4]
> // arrays and sets don't work with pairs
> ```

> ### ForEach:
> If you know anything about JavaScript forEach should be pretty self explanatory<br>
> It essentially just loops through every entry
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
> 
> object.forEach( (key, value, index) => {
>	// do stuff
> });
>
> array.forEach( (value, index) => {
>	// do stuff
> });
> ```
