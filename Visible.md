The `visible` expression lets you control the visibility of a component.

You can create visibility expressions like:
```rs
visible <code>
// Which becomes:
visible @{
    @"L:IsMyComponentVisible, Bool"
}
```

This must be placed inside a component that has a node.

The visibility code is evaluated, and the component is displayed if it returns `true`. 
If it returns `false`, the component disappears.