[Robolectric](http://robolectric.org/) is a library that makes unit testing on Android easier. The main advantage of Robolectric is that it gives you a mock Context instance that you can inject in your tests, both in unit tests and in android instrumentation tests.

In order to inject dependencies with Robolectric, put these two lines in your test classes:
```
      Scope scope = Toothpick.openScope(Constants.TEST_SCOPE);
        Toothpick.inject(this, scope);

```
