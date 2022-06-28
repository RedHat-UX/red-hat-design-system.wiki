## Host Attributes
- ✅ **DO** reflect host attributes that a user would anyways set from the light DOM 
- ⚠️ **Avoid** reflecting host attributes that expose internal state
- ❌ **DONT** reflect host attributes that are strictly for the purpose of styling

```ts
// BAD - Don't allow the user to force `mobile` state in a non-mobile viewport 
/** Whether the element is in a mobile viewport */
@property({ reflect: true, type: Boolean }) mobile = false;

// GOOD - Allow user to force `open` state by setting an attr, and provide additional visibility via `MutationObserver`
/** Whether the dialog is open */
@property({ reflect: true, type: Boolean }) open = false;
```

For things like `mobile` above, prefer to set a class on a private (i.e. shadow DOM) element:
```js
#screenSize = new RHDSScreenSizeController(this);

render() {
  const { mobile } = this.#screenSize;
  return html`
    <div id="container" class=${classMap({ mobile })}>...</div>
  `;
}
```

## Events
- ✅ **DO** extend `Event`
- ✅ **DO** export your subclassed events
- ✅ **DO** set state directly on the event
- ⚠️ **Avoid** reflecting host attributes that expose internal state
- ❌ **DONT** use `new CustomEvent()` - this is a holdover from before `extends Event` was legal

```ts
export class RHJazzHandsSelectEvent extends Event {
  constructor(
    /** The Jazz era selected */
    public era: 'ragtime'|'golden'|'smooth'
  ) {
    super('select');
  }
}
```

## Class Member Ordering
1. Statics
2. Public reactive properties
3. Public fields
4. Private reactive state
5. Private fields
6. Lifecycle methods
    1. `constructor`
    2. `connectedCallback`
    3. `update`
    4. `render`
    5. `firstUpdated`
    6. `updated`
    7. `disconnectedCallback`
7. Private and protected methods
8. Public methods

## JSDoc
Use [JSDoc](https://jsdoc.app/) to document your classes. Every public method and property should have a docstring. For CSS custom properties, shadow parts, slot names, and events, document those on the class' docblock.

### CSS Custom Properties
Document all CSS Custom Properties with the `@cssprop` tag using this template:
```js
/**
 * @cssprop {type} --name - description {@default value} {@deprecated reason}
 */
```
where:
- `type` is a [CSS data type](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Types), and optional if the type is long or unwieldy
- `--name` is the CSS custom property name
- `description` is a terse, declarative sentence fragment
- `value` is the default value (omit the inline tag if not used)
- `reason` is the reason for deprecation, e.g. "use `--new-name` instead" (omit the inline tag if not used)

### CSS Shadow Parts
See the [Shadow DOM Style Guide](https://github.com/RedHat-UX/red-hat-design-system/wiki/Shadow-DOM-Style-Guide#parts)

### Slots
See the [Shadow DOM Style Guide](https://github.com/RedHat-UX/red-hat-design-system/wiki/Shadow-DOM-Style-Guide#slot-names)

### Events
