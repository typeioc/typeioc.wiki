When two or more services depending on each other directly on indirectly, we have a situation of circular dependency. As a result none of the dependent services could be resolved as they quickly get into infinite recursion cycle. Consider following example:

```typescript

builder.register(A)
.as(c => {
    const b = c.resolve(B);

    return { b };
});

builder.register(B)
.as(c => {
    const a = c.resolve(A);

    return { a };
})
```

To prevent this situation from happening TypeIOC has a build-in mechanism of circular dependency run-time detection. In the situation above an attempt to resolve either of services results in a run-time exception explaining which service is circularly dependent.

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const builder = typeioc.createBuilder();

class A {
    constructor(private b){}
}

class B {
    constructor(private a){}
}

builder.register(A)
.as((c) => {
    const b = c.resolve(B);
    return new A(b);
});

builder.register(B)
.as((c) => {
    const a = c.resolve(A);
    return new B(a);
});
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/circular-dependency/index.ts)

</details>

### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

const builder = typeioc.createBuilder();

class A {
    constructor(b){}
}

class B {
    constructor(a){}
}

builder.register(A)
.as((c) => {
    const b = c.resolve(B);
    return new A(b);
});

builder.register(B)
.as((c) => {
    const a = c.resolve(A);
    return new B(a);
});
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/circular-dependency/index.js)

</details>

### [Next](./Lazy-resolution)