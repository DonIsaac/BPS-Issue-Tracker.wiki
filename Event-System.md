# Events

The components of the issue tracker communicate via a central [Publisher/Subscriber](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) system called the [`CentralRepository`](https://github.com/DonIsaac/BPS-Issue-Tracker/blob/acd8732401a44d25526c18a6e815280d360ab01d/src/management/registry.ts#L17). The `CentralRepository` is a singleton attached to the issue tracker container object, which is in turn attached to the `window`. The `CentralRepository` singleton should not be interacted with directly; instead, you should interact with it using the methods provided by inheriting the [`PublisherComponent`](https://github.com/DonIsaac/BPS-Issue-Tracker/blob/acd8732401a44d25526c18a6e815280d360ab01d/src/management/registry.ts#L91) class.

## How to Send and Receive Messages

Components in the Issue Tracker Widget should extend the `PublisherComponent` class. This is a subclass of preact's `Component` class, but contains methods for interacting with the `CentralRepository`.

```typescript
import { PublisherComponent } from './src/management/registry'

class MyComponent extends PublisherComponent {

    constructor(props) {
        super(props) // Make sure you always have a constructor that calls super()!

        // Subscribes this component to a message. The second param is the callback function
        this.subscribe('SOME_MESSAGE', function(...args: any[]) {/* ... */}))

        // More custom initialization logic...
    }

    /**
     * Example of when/how to use publish()
     * When the user clicks something, this component will notify any subscribers of the event,
     * and will pass the MouseEvent object to their callback functions.
     */
    someMouseHandler(e: MouseEvent) {
        this.publish('MY_COMPONENT_MSG', e)
    }
    
    /**
     * Preact will call this before the component is removed from the DOM.
     */
    componentWillUnmount() {
        this.unsubscribe('SOME_MESSAGE') // Remove this component from the CentralRegistry
        // ....
    }

    // ...

}
```

There is also a `Subscribe` decorator method. It can be used as follows:

```typescript
@Subscribe('SOME_MESSAGE')
myCallback(...args: any[]) {
    // This method will be subscribed to the SOME_MESSAGE message
}
```

However, this decorator is buggy and incomplete. For the time being, continue to use the `subscribe()` method.
## Known Issues

* Subscribers registered via the `@Subscribe()` decorator factory will
be notified when the respective `Event` is published, but the `this` argument
is not the correct value (the object instance).

* There is currently no way to unsubscribe Subscribers registered using the `@Subscribe()` decorator factory. 

## List of Events

----


### `OVERLAY_SIG_HIDE`

Signals an `Overlay` to hide. Hidden overlays are not rendered.

#### Parameters

* `id?: Number` - This is the `id` of the `Overlay` to hide. If no `id` is
provided, all `Overlays` will close.

#### Known Publishers

* `Overlay` component

----



### `OVERLAY_SIG_SHOW`

Signals an `Overlay` to be displayed and start rendering.

#### Parameters

* `id: Number` - The `id` of the `Overlay` to display.