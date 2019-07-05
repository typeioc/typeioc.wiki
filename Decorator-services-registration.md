Service registration uses class level decorator to bind a real component to the service under resolution. All registration entries start with the method `provide` and are finalized with a method `register`. The rest of the methods are optional. They follow cascading fluent interface and specify additional registration details.

[IDecorator](https://typeioc.github.io/typeioc/typeioc.idecorator.html)

[IDecoratorRegistration](https://typeioc.github.io/typeioc/typeioc.idecoratorregistration.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const decorator = typeioc.createDecorator();

class TestBase {
    get name() { return null; }
}

@decorator
.provide<Test>(TestBase)
.initializeBy((c, item) => { item.init(); return item; })
.dispose((item) => item.dispose())
.named('TestClass')
.register()
class Test extends TestBase {
    private _name = 'Test';

    constructor() {
        super();
    }

    get name() { return this._name; }

    public init() {
      this._name += ' initialized';
    }

    public dispose() {
      this._name += ' disposed';
    }
}
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/decorator-service-registration/index.ts)

</details>

### [Next](./Decorators-dependencies-resolution)