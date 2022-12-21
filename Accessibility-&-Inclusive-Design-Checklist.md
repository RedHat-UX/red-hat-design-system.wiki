Following this checklist will provide a good accessibility baseline for products and features. This baseline will help catch a significant portion of accessibility issues before products go live. Which will help ensure that our products are accessible to as many people as possible.

## What’s your role?

* [I'm a designer](#im-a-designer)
* [I'm a developer](#im-a-developer)
* [I'm a QA engineer](#im-a-qa-engineer)


## I'm a designer

### Designer tools

#### Color contrast
For checking color contrast, we recommend using:

* [WebAIM’s contrast checker](https://webaim.org/resources/contrastchecker/)
* [Colour Contrast Checker](https://colourcontrast.cc/)
* [Color Contrast Checker for Figma](https://www.figma.com/community/plugin/733159460536249875/A11y---Color-Contrast-Checker)
* [Stark plugin for Adobe XD](https://www.getstark.co/blog/introducing-stark-for-adobe-xd)

#### Color use and color blindness
For checking color use and color blindness, we recommend using:

* [Sim Daltonism app (for Mac)](https://apps.apple.com/us/app/sim-daltonism/id693112260?mt=12)
* [Color Oracle](https://colororacle.org/)
* [Color Blind for Figma](https://www.figma.com/community/plugin/733343906244951586/Color-Blind)


### Basic manual checks
Below are a handful of very basic checks you can easily add to your design process to make sure your designs are as inclusive to all users as possible.

#### Overall
* [ ] I’ve used the same design patterns to solve the same problems.
* [ ] I’ve ensured the same content is available across different devices and platforms.

#### Color
* [ ] I have not relied on color alone to provide meaning or for differentiation of visual elements ([1.4.1](https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=111#use-of-color)).
* [ ] I have ensured that text and interactive elements meet contrast ratio requirements ([1.4.3](https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=111#contrast-minimum)).

  * [ ] All regular-sized text meets 4.5:1 color contrast ratios with its background.
  * [ ] UI elements and large text meet 3:1 color contrast ratios with the background.
  * [ ] Interactive elements, like link text, are differentiated enough from non-interactive elements through a 3:1 color contrast ratio.

#### Images, media & icons
* [ ] I’ve avoided using images of text, since images of text cannot be translated, selected, or understood by assistive tech.
* [ ] I’ve used well-established, therefore recognizable, icons and symbols.
* [ ] Controls should be available to disable an animation triggered by an interaction ([2.3.3](https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=111#animation-from-interactions)).

#### Typography
* [ ] The font style is easy to read. Do not use very thin font faces.
* [ ] The line lengths and line heights are appropriate.

#### Controls
* [ ] I’ve ensured that all controls have a visible text label. If relying on an icon or symbol, the meaning of that icon or symbol is well understood by all users across all cultures.
* [ ] I’ve ensured all controls look like controls with strong perceived affordance.
* [ ] I’ve designed the controls to be large enough for the user to touch (on a screen, 1cm by 1cm minimum) and click (with a mouse).
* [ ] I’ve defined a **focus indicator** style for all interactive elements, which does not rely on color change alone and is obvious and noticeable to users on all background colors that are applicable.
* [ ] Ensure primary calls to action are easy to recognize and reach.
* [ ] On mobile and small devices, interactive elements should be reachable for touching, scrolling, or dismissing.

#### Layout & structure
* [ ] I’ve designed the layout to have a meaningful and logical sequence.
* [ ] The design is flexible enough to handle font size changes, translations, and potential word wrapping, and is still legible up to 200% zoom without losing content or functionality (for example, horizontal scrolling) ([1.4.4](https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=111#resize-text)).
* [ ] Content that is related to or changes due to user interaction is in close proximity to one another.

### Forms
If you’re designing forms, these considerations are necessary.

* [ ] All form elements have permanently visible labels, which are placed above their respective form elements.
* [ ] I’ve given grouped form elements an easily recognizable group heading.
* [ ] Invalid fields are clearly marked and provide associated error messages (e.g. in-line form errors).
* [ ] I’ve done my best to make all forms as short as possible.

### Extra credit
If you’re willing to go a little further to ensure your designs are inclusive, here are some additional aspects to check. Thank you for going the extra mile!

#### Colors & typography
* [ ] Colors between focused states should have a contrast ratio of at least 3:1 ([2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance-minimum.html)).
* [ ] The colors I have used are not oversaturated to the point where it could cause users to become overstimulated or create after images.
* [ ] If the color was removed from the design, the design would still work.
* [ ] Avoid pure white or pure black shades.
* [ ] Support Windows high contrast mode ([use images, not background images](http://adrianroselli.com/2012/08/css-background-images-high-contrast-mode.html)).
* [ ] Avoid [justified body text](https://www.w3.org/TR/WCAG20-TECHS/F88.html).
* [ ] Make sure the main body (paragraph) [text is a minimum of 16px](https://www.smashingmagazine.com/2011/10/16-pixels-body-copy-anything-less-costly-mistake/).

#### Interaction design
* [ ] All elements are _honest_ in their affordance, and could not be conflated with other elements that are different in behavior or function.
* [ ] Links are distinguished from body copy in some way that does not rely on color alone. We suggest an underline, since it’s the most commonly recognizable pattern.
* [ ] Focus indicator borders or outlines should have a thickness of at least 2px ([2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance-minimum.html)).
* [ ] I’ve designed the UI to where the controls are not too close to each other—potentially causing a user to accidentally touch (or click) the wrong one.
* [ ] Indicate swipe gesture support clearly, and provide simple tap-based alternatives.
* [ ] Do not instate "infinite scroll" by default; provide buttons to load more items.
* [ ] Don’t make users perform actions to reveal content unless completely necessary.
* [ ] If the user zoomed in 200%, context between labels and interactive elements would not be lost.
* [ ] Make sure data tables wider than their container can be scrolled horizontally.
* [ ] On long and complex forms, I’ve broken them into discrete sections and/or screens.


## I'm a developer

### Typography
* [ ] The page respects [user font-size preferences](Root-Font-Size).
