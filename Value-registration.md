Value registration is the simplest form of registration. It is useful when no type construction / factory invocation needed at all. We are just registering a value of any type as is to be used by different components. To register a value, we have to use method `asValue` of registration interface.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregistration.asvalue.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const create = (data: string) => ({
    get value() {
        return data;
    }
});

const builder = typeioc.createBuilder();
builder.register(1).asValue('A');
builder.register(2).asValue('B');
builder.register('service')
.as((c) => {
    const a = create(c.resolve<string>(1)).value;
    const b = create(c.resolve<string>(2)).value;
    return `${a} ${b}`;
});
```

[Run examle](https://stackblitz.com/edit/examples-ts?embed=1&file=src/value-registration/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

const create = (data) => ({
    get value() {
        return data;
    }
});

const builder = typeioc.createBuilder();
builder.register(1).asValue('A');
builder.register(2).asValue('B');
builder.register('service')
.as((c) => {
    const a = create(c.resolve(1)).value;
    const b = create(c.resolve(2)).value;
    return `${a} ${b}`;
});
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/value-registration/index.js)

</details>

### [Next](./Registration-metadata)

