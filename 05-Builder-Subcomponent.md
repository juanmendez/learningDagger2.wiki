In this case we have two components `ServerComponent` and `RequestComponent`. We want our `RequestModule` to be a submodule of `ServerModule`. 

Our `ServerModule` states that our `RequestComponent` is its subcomponent.

```Java
@Module(subcomponents = {RequestComponent.class})
```

Our `RequestComponent` states an interface which is going to be used in order to create it as subcomponent.

```Java
@Subcomponent.Builder
    interface Builder {
        Builder requestModule(RequestModule module);
        RequestComponent build();
    }
```

Our `ServerComponent` also provides such builder to be access from it.
`RequestComponent.Builder requestBuilder();`


Now `MainActivity` is going to build the subcomponent directly from `ServerComponent` without injecting it. The reason for any component to declare methods there is to make them public.

```Java
RequestComponent requestComponent = 
Application.serverComponent.requestBuilder(). /**access method declared above**/
requestModule(new RequestModule()).build(); /**access interfaced declared at RequestComponent**/

requestComponent.inject( this );
```
