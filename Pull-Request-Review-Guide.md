When reviewing pull requests for new elements, follow these steps:

1. [Changeset](#changeset)
1. [Conventional Commits](#conventional-commits)
1. [Online Demo](#online-demo)
1. [README](#readme)
1. [Inline Documentation](#inline-documentation)
    1. [Slots](#slots)
    1. [CSS Custom Properties](#css-custom-properties)
    1. [CSS Shadow Parts](#css-shadow-parts)
    1. [Events](#events)
    1. [Class Fields](#class-fields)
    1. [Methods](#methods)

## Changeset

If the PR adds or updates an element, it must contain a changeset.
If the PR does not contain a changeset, it won't trigger a release train,
and won't update the CHANGELOG.

The changeset type should be one of:
- `patch` - for **bug fixes** only
- `minor` - for new elements, or for new APIs in an element
- `major` - for breaking changes to an element or a public library API

## Conventional Commits

In addition, the commit messages for the PR should reflect the changes made.
RHDS follows [conventional commit][conventionalcommit].

In addition to `fix` and `feat` commit types, we also use:
- `chore` - for build tooling, repo management, dependency updates, etc.
- `docs` - for changes to element documentation, including changes to `ux.redhat.com`
- `style` - **NOT** for CSS changes, rather for thigs like linting and code formatting
- `perf` - performance upgrades
- `test` - unit or regression tests

If the commit is for to a particular element, it should use the unprefixed element name for scope.
For example, if the commit adds a breaking feature change to `<rh-jazz-hands>`:

```conventional-commit
feat(jazz-hands)!: change `period` attribute to `era`
```

Commit messages may elaborate in the footer, but not at the expense of the changeset.

### Squashing Commits

If the PR contains commits which don't follow the conventions, it should be squashed.
If any one squashed commit is breaking, that must reflect in the new commit message.

## Online Demo

New elements should have a demo page (under `/demo`) suitable for both manual testing (design review and
accessibility audits) and for automated visual regression testing. In other words, the demo page
should contain instances of each the element's possible initial states, e.g. via attributes, slotted
content or css custom properties.

## README

The element's README file should contain a terse description and a minimal example. It should not
contain any boilerplate or placeholder text.

## Inline Documentation

All element APIs should be documented inline. Depending on the kind of API, the means of documention 
may be slightly different. See the [JSDoc style guide](Custom-Elements-API-Style-Guide#jsdoc).

### Slots

**All** slots must be documented in the element class' docblock.
- See the [shadow DOM style guide](Shadow-DOM-Style-Guide#slot-names)
  for slot naming guidelines.
- See the [JSDoc guide](JSDoc#slots) for documentation guidelines.

### CSS Custom Properties

Element authors _may_ use "private" CSS custom properties to simplify their CSS files or accomplish
other styling needs. Such properties do not need to be documented, but **reviewers should verify** 
with the PR authors that this was their intent.

All other CSS custom properties must be documented. Reviewers should scan element CSS files for
variables and ensure that all public properties are documented. Where possible, existing design tokens
from the [Red Hat Design Tokens][tokens] package should be used or aliased.

- See the [CSS style guide](CSS-Styles) for naming guidelines.
- See the [JSDoc guide](JSDoc#css-custom-properties) for documentation guidelines.

### CSS Shadow Parts

**All** CSS shadow parts must be documented. Reviewers should scan element classes' `render()`
method and any other class methods, getters, controllers, directives, etc., which render Shadow DOM
and ensure that any rendered `part`s are documented.

If any shadow children [export parts][exportparts], those part names should be documented as well.

- See the [shadow DOM style guide](Shadow-DOM-Style-Guide#parts)
for naming conventions.
- See the [JSDoc guide](JSDoc#css-shadow-parts) for documentation guidelines.

### Events

Any events dispatched using `dispatchEvent` in the element's class should have a
corresponding `@fires` docblock.

- See the [custom elements style guide](Custom-Elements-API-Style-Guide#events)
for more info.
- See the [JSDoc guide](JSDoc#events) for documentation guidelines.

### Class Fields

Every public or protected class field must have a docblock containing at least a description.
If the field is decorated with `@property`, the attribute will automatically be added to
the custom-elements manifest.

Private class fields (either ecma private fields starting with `#`, or fields annotated with the
TypeScript `private` keyword) do not need docblocks, but may have them.

- See the [custom elements style guide](Custom-Elements-API-Style-Guide#class-members)
for more info.
- See the [JSDoc guide](JSDoc#class-fields) for documentation guidelines.

### Methods

Like class fields, all public and protected methods should have docblocks with a description,
`@param`, and `@return` tags as needed.

- See the [custom elements style guide](Custom-Elements-API-Style-Guide#class-members)
for more info.
- See the [JSDoc guide](JSDoc#methods) for documentation guidelines.

[conventionalcommit]: https://www.conventionalcommits.org/en/v1.0.0/#summary
[exportparts]: https://www.w3.org/TR/css-shadow-parts-1/#exportparts-attr
[tokens]: https://github.com/RedHat-UX/red-hat-design-tokens
