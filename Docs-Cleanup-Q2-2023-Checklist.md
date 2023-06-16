Checklist for reviewing docs pages in [Docs IA update #1 milestone](https://github.com/RedHat-UX/red-hat-design-system/milestone/4)

Note: Corey is creating XD as as well as Google docs with updated documentation text. When they are ready to go, they get added to the issue and the issue gets a `for dev` tag.

## JSDoc
- [ ] Element has a JSDoc description and summary (both markdown) that's drafted 
  or approved by design
- [ ] Element documents **all** css props, including system tokens, but 
  excluding "private" props beginning with `--_`.
    - element props (e.g. `--rh-avatar-colors`) should be fully documented with defaults and description
    - system tokens (e.g. `--rh-color-gray-60`) *must not* be fully documented, and should only list the token name
    ```ts
    /**
     * @cssprop {<color>} --rh-avatar-colors list of colors to use when generating avatars
     *
     * @cssprop --rh-color-gray-60
     */
    ```


## All pages
- [ ] _**Remove**_ the following from as page as the new related items merge will add it automatically:
```
{% include 'feedback.html' %}
```
- [ ] If needed, the element's related items section can now by updated by editing `docs/_data/realtedItems.yaml`.
- [ ] Remove all `{% section ... %}...{% endsection %}` shortcodes.

## Images
- [ ] All elements should have a `screenshot.png` and `screenshot.svg` for the index listings
- [ ] You _**DO NOT**_ need to set the `--example-img-max-width` variable on every image anymore. (Now that a CSS fix has been applied, the image size will be automatic.)  Instead for inline images use the following shortcode:
```
{% example palette="none",
          alt="",
          src="../footer-anatomy.png" %}
```

## Overview Page
- [ ] Move any descriptive prose for the element which is generally applicable 
  to element JSDoc. Pull it in with `getElementDescription` e.g.
    ```njk
    ## Overview
    {{ tagName | getElementDescription }}
    ```
- [ ] Add any optional, ux-dot site specific content to Usage, under the element 
  description, e.g.
    ```njk
    ## Overview
    {{ tagName | getElementDescription }}
    This is an excellent example of using the [foundations](/foundations/), 
    discussed elsewhere on your favourite website and mine: SAY IT WITH ME: 
    **U**! **X**! ..... **DOOOOOOOOTTTTTTTTT**
    ```
- [ ] Use the new `{% repoStatus type=Element %}` shortcode to include the "Repo status" table on the page, and update the `repoStatus.csv` file under `docs/_data` if needed.

## Style Page
<!-- - [ ] On each table, when possible use `{% tokenValue token="--rh-token-name" %}` instead of hardcoded values. -->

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

- [ ] Add playground element to display basic/default usage:
<pre>
## Usage
{% playground tagName=tagName %}{% endplayground %}
{% cta href="./demo/", target="_blank" %}
View the demo in a new tab
{% endcta %}
</pre>

- [ ] Make sure the following exist:
```
{% renderSlots %}{% endrenderSlots %}

{% renderAttributes %}{% endrenderAttributes %}

{% renderMethods %}{% endrenderMethods %}

{% renderEvents %}{% endrenderEvents %}

{% renderCssParts for='rh-XXX', level=3%}{% endrenderCssParts %}

{% renderCssCustomProperties for='rh-XXX', level=3%}{% endrenderCssCustomProperties %}
```

Note: For elements that have other elements with them, consider [discussion on #948](https://github.com/RedHat-UX/red-hat-design-system/issues/948)
```
<h2>`rh-tabs`:</h2>
{% renderSlots %}{% endrenderSlots %}

{% renderAttributes%}{% endrenderAttributes %}

{% renderMethods %}{% endrenderMethods %}

{% renderEvents %}{% endrenderEvents %}

{% renderCssCustomProperties for="rh-tabs %}{% endrenderCssCustomProperties %}

{% renderCssParts for="rh-tabs" %}{% endrenderCssParts %}

<h2>`rh-tab`:</h2>
{% renderSlots  for="rh-tab" %}{% endrenderSlots %}
...
```

## Accessibility Page
- [ ] If a applicable, add the following:
```
## Focus order
{% include 'accessibility/focusorder.md' %}
``` 
and follow it with element-specific content related to focus order.
- [ ] Add the **ARIA Authoring Practices Guide (APG)** section with the following: `{% include 'accessibility/ariaguide.md' %}`
- [ ] Add the **Web Content Accessibility Guidelines ** section header and blurb with the following: `{% include 'accessibility/wcag.md' %}` and the following guidelines, if applicable:
  - [ ] **SC 1.2.1 Audio-only and Video-only (Prerecorded)**: `{% include 'accessibility/1.2.1-A.md' %}`
  - [ ] **SC 1.2.2 SC 1.2.2 Captions (Prerecorded)**: `{% include 'accessibility/1.2.2-A.md' %}`
  - [ ] **SC 1.4.1 Use of color**: `{% include 'accessibility/1.4.1-A.md' %}`
  - [ ] **SC 2.1.1 Keyboard**: `{% include 'accessibility/2.1.1-A.md' %}`
  - [ ] **SC 2.1.3 Keyboard (No exception)**: `{% include 'accessibility/2.1.3-AAA.md' %}`
  - [ ] **SC 2.4.3 Focus order**: `{% include 'accessibility/2.4.3-A.md' %}`
  - [ ] **SC 2.5.5 Target size (No exception)**: `{% include 'accessibility/2.5.5-AAA.md' %}`
  - [ ] If there guideline isn't listed above, look for it at `docs/_includes/accessibility`, and if not there, make one in that location, naming it and structuring it similarly to the others already there.