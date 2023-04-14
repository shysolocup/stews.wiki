<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # insides
> **Description:** The inside entries of the stew or soup<br>
> **Returns:** `Dependant`<br>
> **Call:** object.insides
> ```js
> const { Stew, Soup } = require('stews');
>
> let stewList = new Stew( ['a', 'b', 'c', 'd'] );
> stewList.insides; // Set(4) { 'a', 'b', 'c', 'd' }
>
> let stewPair = new Stew( { key0: 'value0', key1: 'value1' } );
> stewPair.insides; // Map(2) { 'key0' => 'value0', 'key1' => 'value1'}
>
> let soupList = new Soup( ['a', 'b', 'c', 'd'] );
> soupList.insides; // ['a', 'b', 'c', 'd']
>
> let soupPair = new Soup( { key0: 'value0', key1: 'value1' } );
> soupPair.insides; // {key0: 'value0', key1: 'value1'}
> ```