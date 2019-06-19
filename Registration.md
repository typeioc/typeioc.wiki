Every component use case starts with the registration. This is how we let the library know what to track. We register the component by registering corresponding service. The power of the service is that it could be represented by any JavaScript object. But there are different ways of registering it.

* [Factory registration](./Factory-registration)
* [Type registration](./Type-registration)
* [Self registration](./Self-registration)
* [Value registration](./Value-registration)

Depending on a type of registration chosen, there are certain constraints applied to the algorithm of resolution. Registration also defines additional service metadata:

* [Initialization](./Registration-metadata#initialization)
* [Lazy instantiation](./Registration-metadata#lazy-instantiation)
* [Naming](./Registration-metadata#naming)
* [Life cycle](./Registration-metadata#re-usability--life-cycle)
* [Ownership](./Registration-metadata#ownership)

Before we can register a service, we have to create an instance of ContainerBuilder object. It exposes method `register` for all forms of registration.

```typescript
const builder = typeioc.createBuilder();
builder.register('service').as(...);
```
[Container builder](https://typeioc.github.io/typeioc/typeioc.icontainerbuilder.html)

[Synopsis](https://typeioc.github.io/typeioc/typeioc.icontainerbuilder.register.html)

### [Next](./Factory-registration)
