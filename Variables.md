Variables in PAML can be done by using double braces (`{{}}`), and variables can be set by using the `<set>` tag. Keep in mind that variables are case sensitive.

# Example
```html
<set name="personName">John</set>
Hello, {{personName}}!

<!-- Expected Output -->
Hello, John!
```