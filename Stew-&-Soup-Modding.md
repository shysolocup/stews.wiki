<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # Stew & Soup Modding
> **Description:** Stews and soups have two built in ways that you can mod it to create your own methods:<br>
> - function
> - property
>
> look below to see how they work and how to use them
>
> <br>
>
> > ## function
> > **Description:** Used to make new stew and soup functions easily<br>
> > **Arguments:** `name`, `Function`<br>
> > **Returns:** `[class StewFunctionMaker/SoupFunctionMaker]`
> > ```js
> > const { Stew, Soup } = require('stews');
> >
> > new Soup.function("multiPush", (/**/) => {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > });
> >
> > new Stew.function("multiPush", (/**/) => {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > });
> > 
> > let stew = new Stew( [1, 2] );
> > let soup = new Soup( [1, 2] );
> > 
> > stew.multiPush(3, 4); // [1, 2, 3, 4]
> > soup.multiPush(3, 4); // [1, 2, 3, 4]
> > ```
>
> <br>
>
> > ## property
> > **Description:** Used to make new stew and soup properties easily<br>
> > **Arguments:** `name`, `value`<br>
> > **Returns:** `[class StewPropertyMaker/SoupPropertyMaker]`<br>
> > **Aliases:** prop<br>
> > ```js
> > const { Stew, Soup } = require('stews');
> >
> > new Stew.property("prop1", "this is a new stew prop");
> > new Soup.property("prop1", "this is a new soup prop");
> >
> > new Stew.property("prop2", () => { return this.length; });
> > new Soup.property("prop2", () => { return this.length; });
> >
> > let stew = new Stew( ["a", "b", "c"] );
> > let soup = new Soup( ["a", "b", "c"] );
> >
> > console.log(stew.prop1); // "this is a new stew prop"
> > console.log(stew.prop2); // 3
> >
> > console.log(soup.prop1); // "this is a new soup prop"
> > console.log(soup.prop2); // 3
> > ```