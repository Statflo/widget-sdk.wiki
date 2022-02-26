# Table of contents
1. [Quick Start](#quick-start)
2. [Managing State](#managing-state)
    - [Sending state updates](#sending-state-updates)
    - [Receiving state updates](#receiving-state-updates)
3. [Third Example](#third-example)
4. [Fourth Example](#fourth-examplehttpwwwfourthexamplecom)


## Quick start

```
import { WidgetClient } from "@statflo/widget-sdk";

const client = new WidgetClient({ 
  id: name,
  window,
  createWidgetState: (id) => ({ id })
});
```

Initialization mandatory properties:

- `id` the unique string identifier of this widget.
- `window` the window object that will be used to `.postMessage()` to the container client. 
  - For server-side rendered JS, a synthetic window can be used to build successfully such as the [domino](https://www.npmjs.com/package/domino) NPM package.
- `createWidgetState` is a function that takes the widget id and returns an object with all the initial properties of the widget state.


## Managing state
- A widget's state can be modified by invoking the `client.setState()`. 
- One property can be changed at a time
  - For example in order to store `"myValue"` into the property `"myProp"` one would execute `client.setState("myProp", "myValue")`.
- Widget state updates propagate to the container, and subscribers to the container's state as well. _**See container receiving state updates for more info.**_

### Sending state updates
```
client.setState("header", "my cool widget");
```

### Receiving state updates
```
import { ContainerMethods } from "@statflo/widget-sdk/dist/shared";

client.on(ContainerMethods.setState, (e) => {
  const { property, value } = e.payload;
  ... 
});
```