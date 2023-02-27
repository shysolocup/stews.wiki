<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Getting Information
Information can be gathered from Regos using a few methods:
> ### Fetch:
> Fetch takes an entry (either key or index) and returns info depending on what type the rego is<br>
> Fetch has the aliases get() and find()
> ```js
> const rego = new Rego({ "a": 1, "b": 2 });
> 
> rego.fetch("b"); // {key: 'b', value: 2, index: 1}
> rego.fetch(1); // same as the one above ^
> ```

> ### Keys Values and Entries:
> Keys values and entries return an array of stuff
> ```js
> const rego = new Rego({ "a": 1, "b": 2 });
> 
> rego.keys; // ['a', 'b']
> rego.values; // [1, 2]
> rego.entries; // [ ['a', 1], ['b', 2] ]
> ```

> ### List and Pair:
> List returns an array while pair returns an object<br>
> pair only works on objects and maps
> ```js
> const object = new Rego({ "a": 1, "b": 2 });
> const array = new Rego([1, 2, 3, 4]);
>
> object.list(); // [ ['a', 1], ['b', 2] ]
> object.pair(); // { a: 1, b: 2 }
>
> array.list(); // [1, 2, 3, 4]
> // arrays and sets don't work with pairs
> ```

> ### ForEach:
> If you know anything about JavaScript forEach should be pretty self explanatory<br>
> It essentially just loops through every entry
> ```js
> const object = new Rego({ "a": 1, "b": 2 });
> const array = new Rego([1, 2, 3, 4]);
> 
> object.forEach( (key, value, index) => {
>	// do stuff
> });
>
> array.forEach( (value, index) => {
>	// do stuff
> });
> ```
