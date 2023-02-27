<div align="center" text-align="center">
<h1><u> Rego Documentation </u></h1>
</div>
<br>

## Getting Information
Information can be gathered from Regos using a few methods:
> ### Fetch:
> Fetch takes an entry (either key or index) and returns info depending on what type the rego is
```js
const rego = new Rego({ "a": 1, "b": 2 });

rego.fetch("b")
