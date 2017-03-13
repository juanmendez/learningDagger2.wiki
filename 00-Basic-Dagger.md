Here our application is based on a single component named `CoffeeComponent`. It allows only CoffeeDrinker.class to be allowed to inject the module.

In this way CoffeeDrinker is able to start up with a fresh `Cup`. The cup has access to `CoffeeMachine`, and having also other dependencies is able to start up making coffee, then it pours it. 

This demo relies on a single component. Just remember a component is an interface which serves as a contract with Android Components