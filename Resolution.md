Resolution is the process dual to registration. Once all the services were registered, we can start resolving them receiving constructed components. All the component dependencies are resolved as well. Every resolution starts with a container - the root life cycle scope. To create a container we use a method `build` from the`IContainerBuilder` instance. Services also could be resolved with [dynamic dependencies](./Dynamic-dependencies-resolution) and [cached](./Cached-resolution) options.

[IContainerBuilder](https://typeioc.github.io/typeioc/typeioc.icontainerbuilder.html)

[Synopsis](https://typeioc.github.io/typeioc/typeioc.icontainerbuilder.build.html)

Having an instance of container, a service could be resolved in a several ways, including direct, named, asynchronous and cached resolutions.

[IContainer](https://typeioc.github.io/typeioc/typeioc.icontainer.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const builder = typeioc.createBuilder();
builder.register('A')
.as((c, value) => ({ a: value }));

builder.register('B')
.as(() => ({ b: 'b' }))
.named('B1');

const container = builder.build();

const a = container.resolve<{a: string}>('A', 'a');
const b = container.resolveNamed<{b : string}>('B', 'B1');
const c = container.tryResolve('C');

const b1 = container.resolveWith<{b: string}>('B')
.attempt()
.name('B1')
.exec();
```



[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/resolution/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

const builder = typeioc.createBuilder();
builder.register('A')
.as((c, value) => ({ a: value }));

builder.register('B')
.as(() => ({ b: 'b' }))
.named('B1');

const container = builder.build();

const a = container.resolve('A', 'a');
const b = container.resolveNamed('B', 'B1');
const c = container.tryResolve('C');

const b1 = container.resolveWith('B')
.attempt()
.name('B1')
.exec();
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/resolution/index.js)

</details>

### [Next](./Dynamic-dependencies-resolution)