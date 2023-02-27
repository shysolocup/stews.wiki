<div align="center" text-align="center">
<h1><u> Stew Documentation </u></h1>
</div>
<br>

## Getting Indexes
There are a few ways to get indexes of entries in stews:
> ### IndexOf
> If you have experience with JavaScript this should be pretty self explanatory<br>
> It gets the index of a key
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew(["a", "b", "c", "d"]);
>
> object.indexOf("b"); // 1
> array.indexOf("c"); // 2
> ```

> ### Fetch
> Fetch has an index value
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew(["a", "b", "c", "d"]);
>
> object.fetch("b").index; // 1
> array.fetch("c").index // 2
> ```

> ### ForEach
> ForEach has an index value
> ```js
> const object = new Stew({ "a": 1, "b": 2 });
> const array = new Stew([1, 2, 3, 4]);
> 
> object.forEach( (key, value, index) => {
>	console.log(index);
> });
>
> array.forEach( (value, index) => {
>	console.log(index);
> });
> ```