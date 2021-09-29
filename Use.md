A `use` expression evaluates a template with arguments passed:
```rs
use <template: path> {
    <ident>: <expr>,
    ...
}
/// Which becomes:
use MyTemplate {
    node: "ThisIsANode"
}
```

`template`: The path of the template to evaluate.

Inside the braces, the values of each template argument are given, much like constructing a `struct`.

If values are not given, default values will be used if they exist. If they don't, say hello to an error.