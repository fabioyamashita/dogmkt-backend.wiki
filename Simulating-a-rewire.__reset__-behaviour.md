# Simulating a rewire reset() behaviour

## The problem

In a test suite, I encountered an issue while trying to create two tests using the same function but with different behaviors.

## Solution

After seeking a solution, I came across a [suggestion](https://github.com/jhnns/rewire/issues/71) to call rewire() again. However, simply calling rewire() didn't fully resolve the problem.

To make it work, I had to, in addition to calling rewire() again, set the module I was importing to `undefined` for each test.

## Example

```js
  beforeEach(() => {
    authController = rewire('../../src/controllers/authController');
  });

  afterEach(() => {
    authController = undefined;
  });
```

You can access the complete example at:

## Reference
https://github.com/jhnns/rewire/issues/71