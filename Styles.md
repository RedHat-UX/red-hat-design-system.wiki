## Including styles in your components

For developer ergonomics we separate our CSS from our TS files.  This declutters the TS file and helps with syntax highlighting.  We then leverage [lit-css](https://github.com/bennypowers/lit-css) to import and embed the styles into the component at build time.  When making a new component that contains styles, the component should have a corresponding `.css` file with the identical name as its corresponding `.ts` file.

### Example

```
rh-footer/
  rh-footer-block.ts
  rh-footer-block.css
```

rh-footer-block.ts
```ts
import style from './rh-footer-block.css';

export class RhFooterBlock extends LitElement {
  static readonly styles = style;
  ...
}
```


## Lightdom CSS

While we encourage developers to style components using the built in scoping method, (i.e. using the styles class field) occasionally we need to include page level styles to target elements that we are unable to style from within the component.  We refer to these as "lightdom styles" or "lightdom CSS".

#### Example

In `rh-footer`, we need to style the nested `<li>` and `<a>` tags within our component to maintain semantic lists. In web components, we are currently unable to style slotted elements that are not that direct children of a component using the `::slotted()` sudo selector.  To solve this we include a file called `rh-footer-lightdom.css`.

#### Including a lightdom CSS file

By default, all `.css` files are not published in `@rhds/elements`.  This is because the contents of those files are meant to be imported into the web component at build time (see ["Including styles in your components"](https://github.com/RedHat-UX/red-hat-design-system/wiki/Styles#including-styles-in-your-components) section above).  To enable `.css` files as being able to be packaged add a `-lightdom.css` to the file name.  We include the following publishing pattern in our package.json for this purpose.

```json
{
  "files": [
    "elements/*/*-lightdom.css",
    ...
  ]
}
```

Make sure that you include instructions for adding this lightdom css file in the documentation for the component.