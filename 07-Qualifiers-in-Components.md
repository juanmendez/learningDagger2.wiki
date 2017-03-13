Speaking about third party classes, in this demo we have a class not associated with our dagger environment called ```Orm```.
We can provide it as described in the previous page. But now the question arises what if we want to make one for each component? We can do that by making Orm for each component to be of a specific qualifier.

So lets do the following
- Orm in ServerComponent is going to be of qualifier type `@RootScope`
- Orm in RequestComponent is going to be of qualifier type `@ChildScope`
- Orm accessed through all components simply skips a qualifier.



