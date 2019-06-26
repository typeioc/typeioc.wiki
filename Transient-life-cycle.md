When transient life time cycle is chosen during registration of a specific service, every single resolution / request of that service returns new component instance. This rule applies to factory registration - factory function will be called for every request, as well as type and self registrations - new instances of component will be created. Value resolution would return the same value though. Transient resolution rule spreads across life time scopes as well. Every nested container will return a new instance as well.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.transient.html)

When specifying transient life cycle during registration, `transient` method could be omitted as it is the default value.

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const state = {
    data: {},
    add: (value) => {
        const bucket = state.data[value] || 0;
        state.data[value] = bucket + 1;
    }
};

class A {
    constructor() {
        state.add('A');
    }
}

const create = () => {
    state.add('B');

    return { };
};

const builder = typeioc.createBuilder();
builder.register('create')
.as(() => create());

builder.register('A').asType(A);
builder.register(A)
.asSelf().transient();
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/transient-scope/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

const state = {
    data: {},
    add: (value) => {
        const bucket = state.data[value] || 0;
        state.data[value] = bucket + 1;
    }
};

class A {
    constructor() {
        state.add('A');
    }
}

const create = () => {
    state.add('B');

    return { };
};

const builder = typeioc.createBuilder();
builder.register('create')
.as(() => create());

builder.register('A').asType(A);
builder.register(A)
.asSelf().transient();
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/transient-scope/index.js)

</details>

### [Next](./Singleton-life-cycle)
