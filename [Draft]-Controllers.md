## Direction Controller
File `lib/DirController.ts`

### Description

Discovers and reports the host element's closest `dir`,
even across shadow roots. Does not observe DOM changes.
see https://caniuse.com/css-dir-pseudo

### Example Usage
File: `elements/rh-secondary-nav/rh-secondary-nav.ts`

Importing the controller

`import { DirController } from '../../lib/DirController.js';`

Adding the controller

`#dir = new DirController(this);`

Using the controller

```javascript
const navClasses = { rtl: this.#dir.dir === 'rtl' };
...
return html`
    <nav part="nav" class="${classMap(navClasses)}">
    ...
```

## Screen Size Controller
File `lib/ScreenSizeController.ts`

### Description

Used to determine the current size of the screen inside of a component.