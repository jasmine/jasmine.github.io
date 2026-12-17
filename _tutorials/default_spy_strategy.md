---
layout: article
title: Default Spy Strategy
---

# Default Spy Strategy

You can customize the default spy strategy used by Jasmine when it creates spies. Normally, the default strategy
is `.and.stub()`, which returns `undefined` if the spy is called. To change this, use the `jasmine.setDefaultSpyStrategy`
helper in a `beforeEach()` or `beforeAll()` block.

```javascript
beforeEach(function() {
  jasmine.setDefaultSpyStrategy(and => and.returnValue("Hello World"));
});

it("returns the value Hello World", function() {
  const spy = jasmine.createSpy();
  expect(spy()).toEqual("Hello World");
});
```

Call `jasmine.setDefaultSpyStrategy` with no arguments to remove a custom default. This can be helpful if you want
to temporarily create a spy strategy for a series of spies.

```javascript
it("throws if you call any methods", function() {
  jasmine.setDefaultSpyStrategy(and => and.throwError(new Error("Do Not Call Me")));
  const program = jasmine.createSpyObj(["start", "stop", "examine"]);
  jasmine.setDefaultSpyStrategy();

  expect(() => {
    program.start();
  }).toThrowError("Do Not Call Me");
});
```

## Giving a spy a reusable behavior

Use `jasmine.addSpyStrategy` when several spies need the same behavior but
you don't want to change what other spies do by default. For example, specs
for a callback-based API can share a strategy that delivers a chosen result:

```javascript
describe("a callback-based lookup", function() {
  beforeEach(function() {
    jasmine.addSpyStrategy("callBackWith", function(result) {
      return function(id, callback) {
        callback(result);
      };
    });
  });

  it("delivers the configured result to the caller", function() {
    const lookup = jasmine.createSpy("lookup").and.callBackWith("found");
    const receive = jasmine.createSpy("receive");

    lookup(42, receive);

    expect(receive).toHaveBeenCalledOnceWith("found");
  });
});
```

The factory receives `"found"` when the spec configures the spy with
`.and.callBackWith("found")`. The function it returns runs later, when
`lookup(42, receive)` is called, with `42` and `receive` as its arguments.
