### [Home](./Home)

Import TypeIOC instance first:

```typescript
import * as typeioc from 'typeioc';

// or

const typeioc = require('typeioc');
```

For TypeScript add support for experimental decorators:

```json
{
  "compilerOptions": {
    "experimentalDecorators" : true,
    "emitDecoratorMetadata" : true
    ...
  }
}
```

Before we get into detailed explanation, let's take a look at quick example:

```typescript
class SimpleClass {
    private _notSoSimple: NotSoSimpleClass;

    constructor() {
        this._notSoSimple = new NotSoSimpleClass();
    }
}
```

There are a couple of problems with the code above.

SimpleClass knows "too much" about details of NotSoSimpleClass. For example, in future NotSoSimpleClass might take dependencies on its own to complicate things even more. Initialization of _notSoSimple property might be moved to any arbitrary method of SimpleClass making dependency less visible. Unit testing SimpleClass requires substitution of _notSoSimple with some sort of mock, yet setting up different value for the private property. Effectively, this way unit test knows about SimpleClass internal details.

Let's rewrite SimpleClass slightly:

```typescript
class SimpleClass {
    constructor(private _notSoSimple: NotSoSimpleClass) {
        ...
    }
}

class NotSoSimpleClass {
    ...
}
```

Here we made our dependency explicit. But there is a price to pay. Somebody has to instantiate NotSoSimpleClass.

Hollywood Principle
> Don’t Call Us, We’ll Call You!

Hollywood Principle helps reducing coupling in software. It provides a mechanism for keeping classes/components loosely coupled by removing unnecessary references. Dependency Injecting is one example of Hollywood Principle implementation. It provides a mechanism for automatic dependency "substitution" for requested component. This way, for our example, SimpleClass is created with all the dependencies resolved.

## So what is TypeIOC used for

* Dependencies management
* Component life cycle management
* Component behavior manipulation.
* Syntactic sugar / type checking if used with typescript

## How is it used

* Create a container builder instance
* Define dependencies between objects by registering all the required services as components/dependencies
* Create container instance
* Resolve services when needed

Let's register all the components with their dependencies and resolve them:

#### TypeScript
<details>

```typescript
import * as typeioc from 'typeioc'

class SimpleClass {
    constructor(private _notSoSimple: NotSoSimpleClass) {
    }

    public get name() : string {
        return `Simple : ${this._notSoSimple.name}`;
    }
}

class NotSoSimpleClass {
    public get name() : string {
        return 'Not So Simple';
    }
}

const builder = typeioc.createBuilder();
builder.register(NotSoSimpleClass)
.as(() => new NotSoSimpleClass());

builder.register(SimpleClass)
.as((c) => {
    const notSoSimple = c.resolve<NotSoSimpleClass>(NotSoSimpleClass);
    return new SimpleClass(notSoSimple);
});

const container = builder.build();
const instance = container.resolve<SimpleClass>(SimpleClass);
```
[Run example](https://stackblitz.com/edit/examples-ts?embed=1&file=src/getting-started/index.ts)

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

class SimpleClass {

    constructor(notSoSimple) {
      this._notSoSimple = notSoSimple;
    }

    get name() {
        return `Simple : ${this._notSoSimple.name}`;
    }
}

class NotSoSimpleClass {
    get name() {
        return 'Not So Simple';
    }
}

const builder = typeioc.createBuilder();
builder.register(NotSoSimpleClass)
.as(() => new NotSoSimpleClass());

builder.register(SimpleClass)
.as((c) => {
    const notSoSimple = c.resolve(NotSoSimpleClass);
    return new SimpleClass(notSoSimple);
});

const container = builder.build();
const instance = container.resolve(SimpleClass);
```

[Run example](https://stackblitz.com/edit/examples-js?embed=1&file=src/getting-started/index.js)

</details>

### [Next](./Registration)
