Self registration is very similar to type registration, hence shares same benefits and limitations. For self registration we are registering a type as the type itself to participate in resolution process. To register a type, we have to use method `asSelf` of registration interface.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregistration.asself.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

class A {
    public get name(): string {
        return 'A';
    }
}

class B {
    constructor(private a: A) {
    }

    public get name(): string {
        return `${this.a.name} B`;
    }
}

const builder = typeioc.createBuilder();
builder.register(A).asSelf();
builder.register(B).asSelf(A);
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/self-registration/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

class A {
    get name() {
        return 'A';
    }
}

class B {
    constructor(a) {
        this.a = a;
    }

    get name() {
        return `${this.a.name} B`;
    }
}

const builder = typeioc.createBuilder();
builder.register(A).asSelf();
builder.register(B).asSelf(A);
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/self-registration/index.js)

</details>

### [Next](./Registration-metadata)
