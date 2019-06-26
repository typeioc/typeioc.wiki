Singleton life cycle prescribes instances to be created only once regardless of the scope nesting level. In other words, every resolution of the same service will return the same instance.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.singleton.html)

#### Typescript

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
.as(() => create())
.singleton();

builder.register('A')
.asType(A).singleton();
builder.register(A)
.asSelf().singleton();
```
[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/singleton-scope/index.ts)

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
.as(() => create())
.singleton();

builder.register('A')
.asType(A).singleton();
builder.register(A)
.asSelf().singleton();
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/singleton-scope/index.js)

</details>

### [Next]('./Instance-per-container-life-cycle')