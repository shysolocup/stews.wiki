<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # modding
> **Description:** Stews and soups have a few main ways that you can mod them to create your own methods:<br>
> - Function
> - Property
> - Class
> - prototype
>
> look below to see how they work and how to use them
>
> <br>
>
> > ## Function
> > **Description:** Used to make new stew and soup functions easily<br>
> > ***Note:** because of a bug with javascript you can't use [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) with arrow functions so I suggest not using them*<br>
> > **Arguments:** `name`, `Function`, `?primary`<br>
> > - **Primary:** If primary is true it will show up on properties.info and near the top of properties.methods<br>
> >
> > **Returns:** `[class FunctionMaker]`<br>
> > **Aliases:** function, Func, func
> > ```js
> > const { Stew, Soup } = require('stews');
> >
> > new Stew.Function("multiPush", function(/**/) {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > });
> >
> > new Soup.Function("multiPush", function(/**/) {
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
> > ## Property
> > **Description:** Used to make new stew and soup properties easily<br>
> > ***Note:** because of a bug with javascript you can't use [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) with arrow functions so I suggest not using them*<br>
> > **Arguments:** `name`, `value`, `attributes`<br>
> > **Attributes:** { set:Function, enumerable:Boolean, configurable:Boolean, primary:Boolean }<br>
> > - **Set:** Set lets you change what happens when someone tries to set the value of the property
> > - **Primary:** If primary is true it will show up on properties.info and near the top of properties.methods<br>
> >
> > **Returns:** `[class PropertyMaker]`<br>
> > **Aliases:** property, prop, Prop<br>
> > ```js
> > const { Stew, Soup } = require('stews');
> >
> > new Stew.Property("prop1", "this is a new stew prop");
> > new Soup.Property("prop1", "this is a new soup prop");
> >
> > new Stew.Property("prop2", function() { return this.length; });
> > new Soup.Property("prop2", function() { return this.length; });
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
>
> <br>
>
> > ## Class
> > **Description:** Used to make new automatically setup stew and soup classes<br>
> > **Arguments:** `name`, `value`<br>
> > **Returns:** `[class ClassMaker]`<br>
> > **Aliases:** class<br>
> > ```js
> > const { Soup } = require('stews');
> >
> > new Soup.Class("Leaderboard", class {
> >     constructor(func) {
> >         let parent = this.parent;
> > 
> >         if (!func) func = function(a, b) {
> >             return b - a;
> >         }
> >
> >         return parent.sortBy(parent.values, func);
> >     }
> > });
> >
> >
> > let thing = new Soup({
> >     player1: 50,
> >     player2: 10,
> >     player3: 100,
> > });
> >
> >
> > console.log(new thing.Leaderboard()); // { player3: 100, player1: 50, player2: 10 }
> > ```
>
> <br>
>
> > ## prototype
> > **Description:** Not recommended but the usual way that things are made in javascript<br>
> > ```js
> > const { Stew, Soup } = require('stews');
> >
> > Stew.prototype.multiPush = function(/**/) {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > };
> >
> > Soup.prototype.multiPush = function(/**/) {
> >     Array.from(arguments).forEach( (value) => { this.push(value); });
> > };
> > 
> > let stew = new Stew( [1, 2] );
> > let soup = new Soup( [1, 2] );
> > 
> > stew.multiPush(3, 4); // [1, 2, 3, 4]
> > soup.multiPush(3, 4); // [1, 2, 3, 4]
> > ```