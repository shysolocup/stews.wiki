<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Creating Stews
When created, stews default to sets if nothing is given
```js
const { Stew } = require('stews');

const stew = new Stew();
```
If you want to make a blank stew with a certain type you can do this:
```js
const stew = new Stew(Map); // blank map stew
const stew = new Stew(Object); // blank map stew

const stew = new Stew(Set); // blank set stew
const stew = new Stew(Array); // blank set stew
```
<br>

## Creating Soups
When created, soups default to arrays if nothing is given
```js
const { Soup } = require('stews');

const soup = new Soup();
```
If you want to make a blank soup with a certain type you can do this:
```js
const soup = new Soup(Object); // blank object soup
const soup = new Soup(Map); // blank object soup

const soup = new Soup(Array); // blank array soup
const soup = new Soup(Set); // blank array soup
```
<br>

## Creating From
You can also create new stews/soups from other things like arrays, objects, sets, maps, strings, and other stews and soups
```js
const { Stew, Soup } = require('stews');

const stew = Stew.from( [1, 1, 1, 1] ); // [1]
const soup = Soup.from( [1, 1, 1, 1] ); // [1, 1, 1, 1]
```
<br>

## Brewing
Strings, arrays, objects, maps, and sets all have a function called brew() which turns them into stews or soups<br>
You can specify the type if not given it defaults to soups<br>
It has the same effect as new and from()
```js
const { Stew, Soup } = require('stews');

// you can leave the Soup ones blank because it defaults to soup
let soup = string.brew(Soup);
let stew = string.brew(Stew);

let soup = array.brew(Soup);
let stew = string.brew(Stew);

let soup = object.brew(Soup);
let stew = object.brew(Stew);

let soup = map.brew(Soup);
let stew = map.brew(Stew);

let soup = set.brew(Soup);
let stew = set.brew(Stew);
```
<br>

## Stew & Soup Parameters
Stews and soups are created under different guidelines depending on what is given, they take arrays, objects, maps and sets<br><br>
Strings if given are turned into arrays or sets if they don't specify the type<br><br>
For stews objects are made into maps and arrays are made into sets<br>
For soups maps are made into objects and sets are made into arrays
```js
new Stew( {"a": 1, "b": 2} ); // object is turned into a map
new Stew( [1, 2, 3, 4] ); // array is turned into a set
new Stew( "abc" ); // string is turned into an set
// sets and maps stay the same if given

new Soup( new Map([ ["a", 1], ["b", 2] ]) ); // map is turned into an object
new Soup( new Set([1, 2, 3, 4]) ); // set is turned into an array
new Soup( "abc" ); // string is turned into an array
// arrays and objects stay the same if given
```
Strings also have an optional splitter value that you can set if you want it to split a certain way<br>
It defaults to "" meaning that it splits on every letter if you want to split on every word you can change it to " "
```js
new Soup( "abc 123" ); // default "": ['a', 'b', 'c', '1', '2', '3']

new Soup( "abc 123", " "); // ['abc', '123']
```