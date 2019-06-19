As opposite to factory registration, type registration is intended for construct-able types only: class, function, etc. It uses `new` operator to instantiate the service being resolved. In exchange for this limitation, user gets an advantage of not declaring service dependencies construction. To register a type, we have to use method `asType` of registration interface.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregistration.astype.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

class ABase {
    public get name(): string {
        return null;
    }
}

class A extends ABase {
    public get name(): string {
        return 'A';
    }
}

class B {

    public get name(): string {
        return 'B';
    }
}

function C(a:A, b:B) {
    this._name = 'C';
    this._a = a;
    this._b = b;
}

C.prototype.name = function(): string {
    return `${this._a.name} ${this._b.name} ${this._name}`;
}

const builder = typeioc.createBuilder();
builder.register(ABase).asType(A);
builder.register('B').asType(B);
builder.register(C).asType(C, ABase, 'B');
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/type-registration/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

class ABase {
    get name() {
        return null;
    }
}

class A extends ABase {
    get name() {
        return 'A';
    }
}

class B {
    get name() {
        return 'B';
    }
}

function C(a, b) {
    this._name = 'C';
    this._a = a;
    this._b = b;
}

C.prototype.name = function() {
    return `${this._a.name} ${this._b.name} ${this._name}`;
}

const builder = typeioc.createBuilder();
builder.register(ABase).asType(A);
builder.register('B').asType(B);
builder.register(C).asType(C, ABase, 'B');
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/type-registration/index.js)

</details>

### [Next](./Self-registration)