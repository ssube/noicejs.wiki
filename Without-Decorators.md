The decorators intentionally have very small implementations, so the injection can still be used without them.

The most important part of the process is `attachDependencies`, exported by the library as a function. The `Inject` decorator is effectively just:

```
function FooClass(injected) {
  // es5-style constructor
}

attachDependencies(FooClass, [Interface]);
```

This is identical to:

```
@Inject(Interface)
class FooClass {
  constructor(injected) {
    // es6-style class
  }
}
```