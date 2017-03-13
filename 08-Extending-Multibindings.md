[01.Multibinding](https://github.com/juanmendez/learningDagger2/wiki/01.Multibinding) showed how to share across different modules which were all bundled with the same component. This demo is very similar except now the binding is going across different components, in our case only two.

For a subcomponent to do multibinding, it requires parent module to access what is being shared across.

```Java
    /**
     * ServerComponent
     * make available to submodules
     */
    Set<String> set();
    Map<String, Integer> map();
```

Now our RequestComponent is only a consumer which doesn't require to make that declaration to any subcomponent.
So you can find all the binding concatenation taking place in the two modules `ServerModule` and `RequestModule`
