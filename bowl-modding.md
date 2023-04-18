<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # bowl modding
> **Description:** Like stews and soups there are a few main ways to mod bowls:<br>
> - Function
> - Property
> - prototype
>
> look below to see how they work and how to use them
>
> <br>
>
> > ## Function
> > **Description:** Used to make new bowl functions easily<br>
> > ***Note:** because of a bug with javascript you can't use [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) with arrow functions so I suggest not using them*<br>
> > **Arguments:** `name`, `Function`, `?primary`<br>
> > - **Primary:** If primary is true it will show up on properties.info and near the top of properties.methods<br>
> >
> > **Returns:** `[class BowlFunctionMaker]`<br>
> > **Aliases:** function, Func, func
> > ```js
> > const { Stew, Soup, Bowl } = require('stews');
> >
> > new Bowl.Function("multiPush", function(/**/) {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > });
> >
> > let list1 = new Soup( [1, 2] );
> > let list2 = new Soup( [1, 2] );
> >
> > let bowl = new Bowl(list1, list2);
> > 
> > bowl.multiPush(3, 4); // [ [1, 2, 3, 4], [1, 2, 3, 4] ]
> > ```
>
> <br>
>
> > ## Property
> > **Description:** Used to make new bowl properties easily<br>
> > ***Note:** because of a bug with javascript you can't use [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) with arrow functions so I suggest not using them*<br>
> > **Arguments:** `name`, `value`, `attributes`<br>
> > **Attributes:** { set:Function, enumerable:Boolean, configurable:Boolean, primary:Boolean }<br>
> > - **Set:** Set lets you change what happens when someone tries to set the value of the property
> > - **Primary:** If primary is true it will show up on properties.info and near the top of properties.methods<br>
> >
> > **Returns:** `[class BowlPropertyMaker]`<br>
> > **Aliases:** property, prop, Prop<br>
> > ```js
> > const { Stew, Soup, Bowl } = require('stews');
> >
> > new Bowl.Property("prop1", "this is a new bowl prop");
> >
> > new Bowl.Property("prop2", function() { return this.depth; });
> >
> > let list1 = new Soup( [1, 2] );
> > let list2 = new Soup( [1, 2] );
> >
> > let bowl = new Bowl(list1, list2);
> >
> > console.log(bowl.prop1); // "this is a new bowl prop"
> > console.log(bowl.prop2); // 2
> > ```
>
> <br>
>
> > ## prototype
> > **Description:** Not recommended but the usual way that things are made in javascript<br>
> > ```js
> > const { Stew, Soup, Bowl } = require('stews');
> >
> > Bowl.prototype.multiPush = function(/**/) {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > };
> >
> > let list1 = new Soup( [1, 2] );
> > let list2 = new Soup( [1, 2] );
> >
> > let bowl = new Bowl(list1, list2);
> > 
> > bowl.multiPush(3, 4); // [ [1, 2, 3, 4], [1, 2, 3, 4] ]
> > ```