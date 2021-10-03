Templates and behavior expressions are what lets you actually do stuff with `behave`.

### What is a template?

A template is essentially a function that can be `use`d inside the `behavior` element (or inside other `template`s).

The template can then generate behavior expressions according to the arguments it receives.

### Behavior expressions

`behave` has many behavior expressions:
1. [`use`](https://github.com/Synaptic-Simulations/behave/wiki/Use)
2. [`component`](https://github.com/Synaptic-Simulations/behave/wiki/Component)
3. [`animation`](https://github.com/Synaptic-Simulations/behave/wiki/Animation)
4. [`visiblity`](https://github.com/Synaptic-Simulations/behave/wiki/Visiblity)
5. [`emissive`](https://github.com/Synaptic-Simulations/behave/wiki/Emissive)
6. [`interaction`](https://github.com/Synaptic-Simulations/behave/wiki/Interaction)
7. [`events`](https://github.com/Synaptic-Simulations/behave/wiki/Events)
8. [`update`](https://github.com/Synaptic-Simulations/behave/wiki/Update)
9. [`inputevent`](https://github.com/Synaptic-Simulations/behave/wiki/Input-Event)

### Writing a template

A template definition has the form:
```rs
template <ident>(<ident>: <type>, <ident>: <type> = <expr>) {
    <anything_that_can_go_in_behavior>
}
// This would be:
template MyTemplate(node: str, id: num = 0) {
    // Stuff
}
```

`anything_that_can_go_in_behavior`:
1. Any behavior expression
2. An expression that either evaluates into a behavior expressions or `none` (like `if`s and `switch`es.
3. [Variable declarations](https://github.com/Synaptic-Simulations/behave/wiki/Statements#Variables).

Templates can also have default arguments.