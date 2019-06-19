Component life cycle determines how component instance behaves in between resolutions. It affects when and how many times an instance is resolved. TypeIOC supports three types of component life cycle:

* [Transient](./Transient-life-cycle)
* [Singleton](./Singleton-life-cycle)
* [Instance per container](./Instance-per-container-life-cycle)

Every instance of a component is associated with exactly one type of life cycle. This association is defined during service registration and cannot be changed.

Life cycle determines boundaries of life time scope. After all registrations are made, we build an instance of a container using `build` method provided by a `ContainerBuilder`. Container represents a standalone self sufficient collection of registrations and defines a life time scope boundary. Containers could be nested, representing nested life time scopes. The choice of a component life cycle would dictate which life time scopes / containers an instance of a component would belong to and how it would be resolved. Nested containers are created using `createChild` method of `Container` instance.

[ContainerBuilder](https://typeioc.github.io/typeioc/typeioc.icontainerbuilder.html)

[Container](https://typeioc.github.io/typeioc/typeioc.icontainer.html)

### Create container child

[Synopsis](https://typeioc.github.io/typeioc/typeioc.icontainer.createchild.html)

Child container inherits all the registrations from the parent container. Component instances owned by a container are tracked and disposed when the instance of a container is disposed. Containers are disposed using `dispose` method.

### Dispose container instance

[Synopsis](https://typeioc.github.io/typeioc/typeioc.icontainer.dispose.html)

### [Next](./Transient-life-cycle)

