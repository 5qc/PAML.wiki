Functions in PAML can be done by using the `<function>` tag, and can be called by using double brackets (`{{}}`).

# Example
```html
<function name="myFunction" arguments="greeting name">Well {{greeting}}, {{name}}!</function>
{{myFunction(hello, world)}}

<!-- Expected Output -->
Well hello, world!
```