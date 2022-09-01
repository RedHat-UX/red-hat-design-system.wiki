Following this checklist will provide a good accessibility baseline for products and features. This baseline will help catch a significant portion of accessibility issues before products go live. Which will help ensure that our products are accessible to as many people as possible.

## What’s your role at Red Hat?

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


