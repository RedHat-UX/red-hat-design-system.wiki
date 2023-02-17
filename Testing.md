Element unit tests should follow a 'user testing' model, by which we mean that 
_assertions_ should be grouped under _actions_. An _assertion_ is when the state 
of the element or the page is inspected and compared to some expected value. An 
_action_ is when a user action or page state change is simulated or directly 
caused.

## Mocha and Chai

We use [Mocha][mocha] and [chai][chai], via [Web Test Runner][wtr] to run our 
tests and make our assertions. _actions_ should be performed as much as possible 
**only** in `beforeEach` blocks and grouped by `describe` blocks.

An indicator that your tests do not follow these guidelines is when your `it` 
blocks contain `async` functions.

- `async function()` -> actions which change state -> `beforeEach()`
- `function()` -> no state changes -> `it()`

STUB: how to factor actions in describe blocks.

## Inspecting Shadow Roots

STUB: Avoid accessing `shadowRoot`

[mocha]: #
[chai]: #
[wtr]: #
