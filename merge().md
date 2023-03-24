<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # merge()
> **Description:** Merges stews/soups with other objects not limited to stews and soups<br>
> **Arguments:** `objects...`<br>
> **Returns:** `Stew/Soup`<br>
> **Aliases:** concat()<br>
> **Call:** object.merge(object1 ... objectX);
> ```js
> const { Stew, Soup } = require('stews');
>
> // lists
> let list1 = new Stew( [1, 2] );
>
> let list2 = new Stew( [3, 4] );
> let list3 = new Soup( [5, 6] );
> let list4 = new Set( [7, 8] );
> let list5 = [9, 10];
>
> let list = list1.merge(list2, list3, list4, list5); // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>
> // pairs
> let pair1 = new Stew( {key0: "value0"} );
>
> let pair2 = new Stew( {key1: "value1"} );
> let pair3 = new Soup( {key2: "value2"} );
> let pair4 = new Map([ ["key3", "value3"] ]);
> let pair5 = {key4: "value4"};
>
> let pair = pair1.merge(pair2, pair3, pair4, pair5); // {key0: "value0", key1: "value1", key2: "value2", key3: "value3", key4: "value4"}
>
> // others
> let listMix1 = new Stew( ["a"] );
>
> let listMix2 = {"b": "c"};
>
> // when pairs are merged into a list they turn into an array
> let listMix = listMix1.merge(listMix2); // ["a", ["b", "c"]]
>
> let pairMix1 = new Stew( {'key1': "value1"} );
>
> let pairMix2 = ["value0"];
>
> // when lists are merged into a pair the key defaults to the index
> let pairMix = pairMix1.merge(pairMix2); // {key1: "value1", '0': "value0"}
> ```