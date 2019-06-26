Dynamic dependencies feature provides a way of resolving services using different dependencies from those specified initially. A service gets resolved with all the dependencies provided without affecting original registration. All the services resolved with dynamic dependencies get [transient](./Transient-life-cycle) life cycle assigned regardless of initial life cycle specification. For a standalone resolution, `resolveWithDependencies` method from the `IContainer` instance is used. When used within a fluent interface, `dependencies` method is used.

[IContainer]https://typeioc.github.io/typeioc/typeioc.icontainer.html

[IResolveWith]https://typeioc.github.io/typeioc/typeioc.iresolvewith.html

[IDynamicDependency](https://typeioc.github.io/typeioc/typeioc.idynamicdependency.html)

Every dependency has to specify exactly one type of registration:

* [factory](./Factory-registration)
* [factory type](./Type-registration)
* [factory value](./Value-registration)

