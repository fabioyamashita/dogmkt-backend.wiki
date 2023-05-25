# Using rewire to mock non-exported functions (private functions)

## What problem was I facing?

* I couldn't call non-exported (private) functions in my tests.
* I couldn't mock functions that called other functions (the tests were calling the internal functions).

## Solution

* [rewire](https://www.npmjs.com/package/rewire)

Installing this package, I was able to test and mock private functions (for this to work, the functions **MUST NOT** be declared as `const`).

## Examples

### Mocking the behavior of a function
_(This works even for functions that call other functions!)_

Mocking the behaviour of private signToken function:
``` js
    const signTokenMock = jest.fn().mockReturnValue(token);
    authController.__set__("signToken", signTokenMock);
```

### Testing private functions
``` js
    const createSendToken = authController.__get__("createSendToken");
    createSendToken(mockUser, statusCode, res);
```

You can access the complete example at: