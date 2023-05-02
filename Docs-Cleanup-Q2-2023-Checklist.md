Checklist for reviewing docs pages in [Docs IA update #1 milestone](https://github.com/RedHat-UX/red-hat-design-system/milestone/4)

## JSDoc
- [ ] Element has a JSDoc description and summary (both markdown) that's drafted 
  or approved by design
- [ ] Element documents **all** css props, including system tokens, but 
  excluding "private" props beginning with `--_`.

## Overview Page
- [ ] Move any descriptive prose for the element which is generally applicable 
  to element JSDoc. Pull it in with `getElementDescription` e.g.
    ```njk
    {% section %}
    ## Overview
    {{ tagName | getElementDescription }}
    {% endsection %}
    ```
- [ ] Add any optional, ux-dot site specific content to Usage, under the element 
  description, e.g.
    ```njk
    {% section %}
    ## Overview
    {{ tagName | getElementDescription }}
    This is an excellent example of using the [foundations](/foundations/), 
    discussed elsewhere on your favourite website and mine: SAY IT WITH ME: 
    **U**! **X**! ..... **DOOOOOOOOTTTTTTTTT**
    {% endsection %}
    ```
## Guidelines Page
- [ ] Include any guidelines about how to use the component accessibility, for example, if a slot should always have heading inside it.


## Code Page
- [ ] Ensure there's a code snippet / usage example
- [ ] Remove the following section from the code tab:
```
{% renderOverview %}
  ...
{% endrenderOverview %}
```
- [ ] Replace with installation section
```
{% renderInstallation %}{% endrenderInstallation %}
```

- [ ] Add basic/default usage:
<pre>{% band header="Usage" %}
```html
&lt;rh-button&gt;Ok&lt;/rh-button&gt;
```
{% endband %}
</pre>
Note: For elements that have other elements with them, consider [discussion on #948](https://github.com/RedHat-UX/red-hat-design-system/issues/948)

## Accessibility Page
### Keyboard accessibility (if applicable)
- [ ] Add a heading for `## Keyboard accessibility`
- [ ] Ask Corey for the keyboard navigation image, and include the alt text provided.
- [ ] Add a table like the following:
```
| Key | Result |
| --- | ------ |
| Tab | Moves moves focus to/from the button group |
| Arrow keys | Moves moves focus from one button to another in the group |
```

### Focus order (if applicable)
- [ ] Add a heading for `## Focus order`
- [ ] Add the following text: 
```
A logical focus order helps keyboard users operate our websites. Elements need to receive focus in an order that preserves meaning, therefore the focus order should make sense and not jump around randomly. Interactive elements within expanded sections are automatically added to the focus order.
```
- [ ] Ask Corey for the focus order image, and include the alt text provided.

### Touch targets (if applicable)
- [ ] Add a heading for `## Touch targets`
- [ ] Ask Corey for the touch targets image, and include the alt text provided.

### Additional guidelines (if applicable)
- [ ] Add a heading for `## Additional guidelines`
- [ ] Additional guidelines should be a bulleted list.

### Resources
- [ ] Add a heading for `## Resources`
- [ ] Add the following content: 
```
[W3C WAI-ARIA Tab Design Pattern](https://www.w3.org/TR/wai-aria-practices-1.1/#tabpanel) covers the usage of ARIA names, state and roles, as well as the expected keyboard interactions.
```
- [ ] Include list of links to relevant WCAG sections, for example:
```
- Keyboard interactions ([2.1.1](https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html), Level A and [2.1.3](https://www.w3.org/WAI/WCAG21/Understanding/keyboard-no-exception.html), Level AAA)
- Focus order ([2.4.3](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html), Level A) 
- Touch targets ([2.5.5](https://www.w3.org/WAI/WCAG21/Understanding/target-size.html), Level AAA)
```

