Every resolution has an option to cache its results. Cached result is not the same as [singleton](./Singleton-life-cycle/) life cycle instance result. Caching keeps components aside for the sake of providing high performance access. Cache option is available as part of fluent cascading interface starting with the `resolveWith` method.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iresolvewith.cache.html)

`Container` instance has `cache` property. It represents a dictionary of cached components. After component was cached, the access to it is available through `instance` property or `resolve` method of the `cache`.

[IContainer](https://typeioc.github.io/typeioc/typeioc.icontainer.html)

[ICache](https://typeioc.github.io/typeioc/typeioc.icache.html)

[Synopsis](https://typeioc.github.io/typeioc/typeioc.icontainer.cache.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

class A {
    public get name() { return 'A'; }
}

class B {
    public get name() { return 'B'; }
}

const builder = typeioc.builder();
builder.register('A')
    .as(()=> new A());
builder.register('B')
    .as(() => new B())
    .named('b1');

const c = { name: 'C' };

builder.register(c).asValue(c);

const container = builder.build();
const a1 = container
    .resolveWith<A>('A')
    .cache('a1')
    .exec();

const b1 = container
    .resolveWith<B>('B')
    .name('b1')
    .cache()
    .exec();

const c1 = container
    .resolveWith<{name: string}>(c)
    .cache()
    .exec();

const a2 = <A>container.cache.instance.a1;
const b2 = <B>container.cache.instance.b1;
const c2 = container.cache.resolve<{name: string}>('C');
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/cached-resolution/index.ts)

</details>

### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

class A {
    get name() { return 'A'; }
}

class B {
    get name() { return 'B'; }
}

const builder = typeioc.builder();
builder.register('A')
    .as(()=> new A());
builder.register('B')
    .as(() => new B())
    .named('b1');

const c = { name: 'C' };

builder.register(c).asValue(c);

const container = builder.build();
const a1 = container
    .resolveWith('A')
    .cache('a1')
    .exec();
const b1 = container
    .resolveWith('B')
    .name('b1')
    .cache()
    .exec();

const c1 = container
    .resolveWith(c)
    .cache()
    .exec();

const a2 = container.cache.instance.a1;
const b2 = container.cache.instance.b1;
const c2 = container.cache.resolve('C');
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/cached-resolution/index.js)

</details>

### [Next](./Circular-dependencies-resolution)