<div align="center" text-align="center">
<h1>🍲 <u>Stews Documentation</u> 🍲</h1>
</div>
<br>

> # fromDOM()
> **Description:** Lets you get all of the stuff in an HTML DOM element<br>
> **Arguments:** `HTML Element`<br>
> **Returns:** `[class Stew/Soup]`<br>
> **Calls:** 
> - Stew.fromDOM(Element);
> - Soup.fromDOM(Element);
> ```html
> <!DOCTYPE html>
> <html>
> 	<head>
> 		<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/nuttmegg/stews/index.js"></script>
> 	</head>
> 	
> 	<body>
> 		<div id="elem" style="color:black"> thing </div>
>
> 		<script>
> 			let dom = document.getElementById("elem");
> 
> 			let stew = Stew.fromDOM(elem);
>				let soup = Soup.fromDOM(elem);
>
>				stew.style.color = "red";
> 			soup.style.color = "red";
>
> 		</script>
> 	</body>
> </html>
> ```