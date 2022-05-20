## Selectors
- ✅ DO use simple selectors and IDs
  ```html
  <header>
    <slot name="header"></slot>
    <button id="close-button">x</button>
  </header>
  ```
- ✅ DO use class names for repeated elements or with [classMap](https://lit.dev/docs/templates/directives/#classmap)
  ```html
  <header class=${classMap({ mobile, hasHeader })}>
    <slot name="header"></slot>
    <button id="close-button">x</button>
    <nav>${this.links.map(x => html`
      <a href=${x.href} class="header-link">${x.text}</a>`}
    </nav>
  </header>
  ```
- ❌ DON'T use class names, unless (a) for repeated elements or (b) with classMap (for performance)
  ```html
  <header class="rh-jazz-hands__header>
    <slot name="header"></slot>
    <button class="rh-jazz-hands__header__btn__close______x__________sm-sm-lg-sm">x</button>
  </header>
  ```


## Parts 
- ✅ DO expose shadow parts for content containers
  ```html
  <header part="header">
    <slot name="header">
  </header>
  ```
- ⚠️  AVOID exposing shadow parts for 'layout containers'
  ```html
  <div id="container" part="container">
    <header part="header">
      <slot name="header">
    </header>
  </div>
  ```

## Slot Names
- ✅ DO use "header" as a slot name
  ```html
  <header part="header">
    <slot name="header">
  </header>
  ```
- ✅ DO use single words, lower case
  ```html
  <footer part="footer">
    <slot name="footer"></slot>
  </header>
  ```
- ✅ DO use lower dash-case _only when necessary_
  ```html
  <footer part="footer">
    <slot name="footer-prefix">
     <rh-icon icon="foot"></rh-icon>
    </slot>
    <slot name="footer"></slot>
  </header>
  ```
- ❌ DON'T use "heading" as a slot name
  ```html
  <header part="heading">
    <slot name="heading">
  </header>
  ```

## Formatting
Keep attrs inline so long as the line doesn't exceed 80 chars.

For sets of attrs that break lines:
- Place the ID inline with the tag name
- Place attrs at 2 indents from the open tag
- Group related attrs, preferably alphabetically
- Place children at 1 indent from the open tag
- For cleaner git diffs, try to use an attr that's unlikely to be removed as the last in a multiline set

```html
<button id="close-button"
    aria-hidden=${String(this.disabled)}
    aria-label="close"
    ?hidden=${!this.open}
    @click=${this.onClick}>
  <slot name="close-button-text"></slot>
</button>
```
    
    