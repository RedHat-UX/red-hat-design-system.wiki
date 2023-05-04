Checklist for reviewing docs pages in [Docs IA update #1 milestone](https://github.com/RedHat-UX/red-hat-design-system/milestone/4)

Note: Corey is creating XD as as well as Google docs with updated documentation text. When they are ready to go, they get added to the issue and the issue gets a `for dev` tag.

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
Hold off on this tab for now. We can add it later.