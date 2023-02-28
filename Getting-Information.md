<div align="center" text-align="center">
<h1><u> Stews Documentation </u></h1>
</div>
<br>

## Getting Information
**MOST OF THESE ALSO WORK FOR SOUPS**<br><br>
Information can be gathered from stews using a few methods:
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

> ### List and Pair:
> List returns an array while pair returns an object<br>
> pair only works on objects and maps
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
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
