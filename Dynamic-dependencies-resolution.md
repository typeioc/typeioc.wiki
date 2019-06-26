Dynamic dependencies feature provides a way of resolving services using different dependencies from those specified initially. A service gets resolved with all the dependencies provided without affecting original registration. All the services resolved with dynamic dependencies get [transient](./Transient-life-cycle) life cycle assigned regardless of initial life cycle specification. For a standalone resolution, `resolveWithDependencies` method from the `IContainer` instance is used. When used within a fluent interface, `dependencies` method is used.

[IContainer](https://typeioc.github.io/typeioc/typeioc.icontainer.html)

[IResolveWith](https://typeioc.github.io/typeioc/typeioc.iresolvewith.html)

[IDynamicDependency](https://typeioc.github.io/typeioc/typeioc.idynamicdependency.html)

Every dependency has to specify exactly one type of registration:

* [factory](./Factory-registration)
* [factory type](./Type-registration)
* [factory value](./Value-registration)

### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

class ABase {
    name: string;
}

class A extends ABase {
    public get name() {
        return 'A';
    }
}

class B {
    constructor(private d: ABase) {
    }

    public get name() {
        return `B : ${this.d.name}`;
    }
}

const substitute = (value: string) => ({
    name: value
});

const builder = typeioc.createBuilder();
builder.register(ABase).asType(A);
builder.register('B1').asType(B, ABase);
builder.register('B2')
.as((c) => new B(c.resolve<ABase>(ABase)));

const container = builder.build();

const b1 = container.resolve<B>('B1');
const b2 = container.resolveWithDependencies<B>('B1', [{
    service: ABase,
    factory: () => substitute('A - Substitute 1')
}]);

const b3 = container.resolveWithDependencies<B>('B2', [{
    service: ABase,
    factory: () => substitute('A - Substitute 2')
}]);
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/dynamic-dependencies/index.ts)

</details>

### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

class ABase {
}

class A extends ABase {
    get name() {
        return 'A';
    }
}

class B {
    constructor(d) {
        this.d = d;
    }

    get name() {
        return `B : ${this.d.name}`;
    }
}

const substitute = (value) => ({
    name: value
});

const builder = typeioc.createBuilder();
builder.register(ABase).asType(A);
builder.register('B1').asType(B, ABase);
builder.register('B2').as((c) => new B(c.resolve(ABase)));

const container = builder.build();

const b1 = container.resolve('B1');
const b2 = container.resolveWithDependencies('B1', [{
    service: ABase,
    factory: () => substitute('A - Substitute 1')
}]);

const b3 = container.resolveWithDependencies('B2', [{
    service: ABase,
    factory: () => substitute('A - Substitute 2')
}]);
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/dynamic-dependencies/index.js)

</details>

### [Next](./Cached-resolution)
