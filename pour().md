<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # pour()
> **Description:** Converts the stew/soup into a normal array, string, object, map, set, stew, or soup depending on what you put in<br>
> **Arguments:** `?type`, `?joiner`<br>
> **Aliases:** fix()<br>
> **Returns:** `Dependent`<br>
> **Call:** object.pour(?type ?joiner);
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let list = new Stew( [1, 2, 3] ); // Set(3) {1, 2, 3}
>
> list.pour(); // [1, 2, 3]
> list.pour("default"); // Set(3) { 1, 2, 3 }
> list.pour(Array); // [1, 2, 3]
> list.pour(Set); // Set(3) { 1, 2, 3 }
> list.pour(Object); // { '0': 1, '1': 2, '2': 3 }
> list.pour(Map); // Map(3) { '0' => 1, '1' => 2, '2' => 3 }
> list.pour(String); // "123"
> list.pour(String, ','); // "1,2,3"
> list.pour(Stew); // Stew { insides: Set(3) { 1, 2, 3 }, type: "list" }
> list.pour(Soup); // Soup { insides: [1, 2, 3], type: "list" }
>
> // pairs
> let pair = new Stew( {"a": 1, "b": 2, "c": 3} ); // Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
>
> pair.pour(); // {"a": 1, "b": 2, "c": 3}
> pair.pour("default"); // Map(3) { "a" => 1, "b" => 2, "c" => 3 }
> pair.pour(Array); // [ ["a", 1], ["b", 2], ["c", 3] ]
> pair.pour(Set); // Set(3) { ["a", 1], ["b", 2], ["c", 3] }
> pair.pour(Object); // {"a": 1, "b": 2, "c": 3}
> pair.pour(Map); // Map(3) { "a" => 1, "b" => 2, "c" => 3 }
> pair.pour(String); // "abc"
> pair.pour(String, ','); // "a,b,c"
> pair.pour(Stew); // Stew { insides: Map(3) { "a" => 1, "b" => 2, "c" => 3 }, type: "pair" }
> pair.pour(Soup); // Soup { insides: {"a": 1, "b": 2, "c": 3}, type: "pair" }
> ```