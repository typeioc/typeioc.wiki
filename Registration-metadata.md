Every registration has several customization options, things that affect its behavior and resolution process.

## Initialization

Registration might specify an action, performed over a component during resolution.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.initializeby.html)

## Lazy instantiation

Specifies lazily resolved services. [More info](./Lazy-resolution)

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.lazy.html)

## Naming

Registration might have a name associated with it. In this case, a service can be resolved using only the name specified. Named registrations are useful for registering the same service several times under different names.

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.named.html)

## Re-usability / life cycle

Re-usability defines component resolution behavior [More info](./Life-cycle)

### Transient life cycle

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.transient.html)

### Singleton life cycle

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.singleton.html)

### Instance per container life cycle

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.instancepercontainer.html)

## Ownership

Ownership defines component disposal behavior if any provided [More info](./Life-cycle)

[Synopsis](https://typeioc.github.io/typeioc/typeioc.iregisterwithas.dispose.html)


All the methods for the metadata specification are optional and implemented using cascading fluent interface. Cascading priorities: *`initializeBy` -> `dispose` -> `named` -> (`transient` | `singleton` | `instancePerContainer`)*

#### TypeScript

<details>

```typescript
import * as typeioc from 'typeioc';

let state = '';

interface ICreate {
  init: () => void;
  cleanup: () => void;
}

const create = (): ICreate => ({
    init() {
        state+= ' initialized';
    },

    cleanup() {
        state+= ' disposed';
    }
});

const builder = typeioc.createBuilder();
builder.register<ICreate>('ServiceA')
    .as(() => create())
    .initializeBy((c, item) => {
      item.init();
      return item;
     })
    .dispose((item) => item.cleanup())
    .named('A')
    .transient()
    .ownedInternally();
```

</details>

#### JavaScript

<details>

```javascript
import * as typeioc from 'typeioc';

let state = '';

const create = () => ({
    init() {
        state+= ' initialized';
    },

    cleanup() {
        state+= ' disposed';
    }
});

const builder = typeioc.createBuilder();
builder.register('ServiceA')
    .as(() => create())
    .initializeBy((c, item) => {
      item.init();
      return item;
     })
    .dispose((item) => item.cleanup())
    .named('A')
    .transient()
    .ownedInternally();
```

</details>

### [Next](./Life-cycle)