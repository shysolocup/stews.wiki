<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

# Bowl Guide 🥣 (unfinished)
## Description
Bowl is a class that lets you make chain reactions with stews and soups and essentially link them together<br>
They work with most stew and soup functions and are mostly used for chain adding, setting, and deleting from stews and soups<br><br>
See [Bowl](https://github.com/nuttmegg/stews/wiki/Bowl) for more info<br>
```js
const { Stew, Soup, Bowl } = require('stews');

let list1 = new Stew( ["a", "b"] );
let list2 = new Soup( ["c", "d"] );
let list3 = new Soup( ["e", "f"] );

let pair1 = new Stew( {"key0": "value0"} );
let pair2 = new Soup( {"key1": "value1"} );
let pair3 = new Soup( {"key2": "value2"} );


let bowl = new Bowl(list1, list2, list3, pair1, pair2, pair3); 
// Bowl { contents: Soup { insides: [ [Stew], [Soup], [Soup], [Stew], [Soup], [Soup] ], type: 'list' } }
```
<br>

## Main Methods
- **[content](https://github.com/nuttmegg/stews/wiki/content):** The main stuff inside of the bowl and what lets you do things with it
- **[head](https://github.com/nuttmegg/stews/wiki/head):** The first entry in the contents and essentially the main thing it uses to decide some returns
- **[depth](https://github.com/nuttmegg/stews/wiki/depth):** The number of contents in the bowl
- **[grab()](https://github.com/nuttmegg/stews/wiki/grab()):** Lets you get a part of the bowl by index
- **[pull()](https://github.com/nuttmegg/stews/wiki/pull()):** Lets you add parts to a bowl
- **[take()](https://github.com/nuttmegg/stews/wiki/take()):** Lets you remove parts from a bowl
- **[stir()](https://github.com/nuttmegg/stews/wiki/stir()):** Lets you merge the contents of the bowl into its head
<br>

## Chain Reactions
Bowl chaining lets you alter every content in the bowl mainly for adding setting and deleting
<br> <br>
<br>

## Ported Methods
For the most part almost all of the methods from stews and soups are in bowls but there are a few missing either because I couldn't figure out a good way to make them or because I'm lazy and didn't wanna deal with it
<br>

Here's a list of all the methods ported over from stews and soups:<br><br>
delete(), push(), set(), pull(), pop(), shift(), toString(), join(), joinKeys(), joinValues(), includes(), clear(), filter(), keys, values, entries, map(), mapKey(), mapEntry(), isList(), isPair(), isStew(), isSoup(), swig(), chug(), slice(), sort(), reverse(), front(), back(), rename(), merge(), flat(), flatMap(), splice(), includesValue(), scoop(), startsWith(), endsWith(), toUpperCase(), toLowerCase(), replace(), replaceAll(), append(), vary(), split(), keyOf(), valueOf(), indexOf(), entryOf(), indexOfValue(), length, pour(), forEach() and properties
<br><br>