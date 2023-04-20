Checklist for reviewing docs pages in Docs IA milestone #1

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
