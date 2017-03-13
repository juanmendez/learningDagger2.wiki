We made our `RequestRouter` dependency to be instantiated only once no matter how often is declared as injected by a client class. The only requirement is to declared it by assigning on top of the class `@Singleton`. 

If you would like to declare a third party class as a dependency and is a singleton you can do so by doing the following in a module. This was also the way in Dagger 1.x

```Java
@Provides
@Singleton
public ThirdPartyClass providesThirdPartyClass(){
     return new ThirdPartyClass();
}
```