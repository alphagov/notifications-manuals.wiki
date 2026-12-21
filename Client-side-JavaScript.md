
We write our application Javascript in ES6 using [ECMA Script (Javascript native) modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).

To initialise components we continue to use data attributes, but implicitly import and initialise each one.

## Syntax
We use [Class syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#modules_and_classes) with named `export`.

```js
class ClassName {
  constructor() {
    // …
  }

  methodName() {
    // …
  }

  // …
}
```


## Browser support
For browser support we defer to [Design System](https://github.com/alphagov/govuk-frontend/blob/main/docs/contributing/browser-support.md).


## Legacy Javascript syntax
[For reference only. To be deleted](https://github.com/alphagov/notifications-manuals/wiki/GOVUK-Modules-pattern)