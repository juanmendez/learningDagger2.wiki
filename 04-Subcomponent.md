In this case we have two components `ServerComponent` and `RequestComponent`. We want our `RequestModule` to be a submodule of `ServerModule`. Our `ServerComponent` makes it easier by providing a method declared which includes a `RequestModule`.

```Java
RequestComponent newRequestModule(RequestModule requestModule);
```

Our `RequestModule`'s component which is `RequestComponent` must state that its module is going to be a submodule instead.
`@Subcomponent(modules = RequestModule.class)`

It's a bit confusing how this works, but the nice thing is our submodule can benefit from inheriting dependencies of its parent `ServerModule`.