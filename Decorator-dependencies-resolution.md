By using constructor level decorators, we instruct TypeIOC how component dependencies will be resolved in a run time. There are two way to specify resolution mechanism: a more generic `by` method and very specific `resolveValue` method of a decorator instance.

[IDecorator](https://typeioc.github.io/typeioc/typeioc.idecorator.html)

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

const decorator = typeioc.createDecorator();

@decorator
.provide('A')
.register()
class A {
    public get name() { return 'A'; }
}

@decorator
.provide('B')
.named('B1')
.register()
class B {
    public get name() { return 'B'; }
}

class C {
    public get name() { return 'C'; }
}

interface IDepedency {
  name: string;
}

@decorator
.provide('D')
.register()
class D {
  constructor(
    @decorator.by('A').resolve()
    private a: IDepedency,
    @decorator.by('B').name('B1').resolve()
    private b: IDepedency,
    @decorator.resolveValue(new C())
    private c: IDepedency) {

  }

  get name() : string {
    return `${this.a.name} ${this.b.name} ${this.c.name}`;
  }
}

const container = decorator.build();
const d = container.resolve<D>('D');
```

[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/decorator-dependencies-resolution/index.ts)

</details>

### [Next](./Interceptors)