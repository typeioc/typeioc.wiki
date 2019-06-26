Interceptor add-on is used to intercept calls to methods/getters/setters/fields of a provided component. This technique is widely used in Aspect Oriented Programming and helps having a clearer separation of concerns when dealing with vertical slices of functionality.

## Features

* Instance methods substitution

* Prototype methods substitution

* Getters and setters separate substitution

* Fields substitution

* Multiple substitution chains

[IInterceptor](https://typeioc.github.io/typeioc/typeioc.iinterceptor.html)

### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';
import * as Addons from 'typeioc/addons';
import Interceptors = Addons.Interceptors;

class CalcAdd {
    private _a: number;
    private _b: number;

    public get a(): number {
        return this._a;
    }

    public set a(value: number) {
        this._a = value;;
    }

    public get b(): number {
        return this._b;
    }

    public set b(value: number) {
        this._b = value;
    }

    public add() {
        return this.a + this.b;
    }
}

const interceptor = Interceptors.create();

const calcAddIntercepted = interceptor
.intercept(new CalcAdd(), [{
  method: 'a',

  // intercept 'a' getter
  type: Interceptors.CallInfoType.Getter,

  wrapper: (callInfo) => callInfo.get() + (callInfo.source as CalcAdd).b
}, {
  method: 'add',

  // invoke original method
  wrapper: (callInfo) => callInfo.invoke()
}]);

const builder = typeioc.createBuilder();

builder.register(CalcAdd)
.as(() => calcAddIntercepted);

builder.register(CalcAdd)
.as(() => new CalcAdd())
.named('original');
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/interceptors/index.ts)

</details>

### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';
import * as Addons from 'typeioc/addons';
const Interceptors = Addons.Interceptors;

class CalcAdd {
    get a() {
        return this._a;
    }

    set a(value) {
        this._a = value;
    }

    get b() {
        return this._b;
    }

    set b(value) {
        this._b = value;;
    }

    add() {
        return this.a + this.b;
    }
}

const interceptor = Interceptors.create();

const calcAddIntercepted = interceptor
.intercept(new CalcAdd(), [{
  method: 'a',

  // intercept 'a' getter
  type: Interceptors.CallInfoType.Getter,

  wrapper: (callInfo) => callInfo.get() + callInfo.source.b
}, s{
  method: 'add',
  // invoke original method
  wrapper: (callInfo) => callInfo.invoke()
}]);

const builder = typeioc.createBuilder();

builder.register(CalcAdd)
.as(() => calcAddIntercepted);

builder.register(CalcAdd)
.as(() => new CalcAdd())
.named('original');
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/interceptors/index.js)

</details>

### [Next](./Interceptor-substitution-chains)