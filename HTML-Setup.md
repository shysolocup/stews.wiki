<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

## Installation
To set stews up for HTML you can [install the source code](https://github.com/nuttmegg/stews/blob/main/index.js) then edit it to put in your own directory
<br><br>

## Editing For HTML
After you have the source code downloaded create a new folder called stews then create a file called index.js<br>
Once you have that what you need to do is go down to the bottom of the code and remove this line
```js
module.exports = { Stew, Soup, random };
```
<br>

## Importing
After that in your HTML file you should do something like this to import it
```html
<!DOCTYPE html>
<html>
	<head>
		<script type="text/javascript" src="./stews/index.js"></script>
	</head>
</html>
```
Once you have that you can use the stuff in a script
```html
<!DOCTYPE html>
<html>
	<head>
		<script type="text/javascript" src="./stews/index.js"></script>
	</head>
	
	<body>
		<script>
			let thing = new Soup( ["a", "b", "c"] );
			
			document.write(thing[1]); // "b"
		</script>
	</body>
</html>
```