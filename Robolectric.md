[Robolectric](http://robolectric.org/) is a library that makes unit testing on Android easier. The main advantage of Robolectric is that it gives you a mock Context instance that you can inject in your tests, both in unit tests and in android instrumentation tests.

In order to inject dependencies with Robolectric, put these two lines in your test classes:
```
Scope scope = Toothpick.openScope(Constants.TEST_SCOPE);
Toothpick.inject(this, scope);
```

Robolectric creates an application object based on a class TestMotoGymkhanaApplication (in our project). In that class, you put the lines
```
Scope testScope = Toothpick.openScope(Constants.TEST_SCOPE);
testScope.installModules(new GymkhanaModule(getApplicationContext()), new TestModule(getApplicationContext()));
```

You can create different configurations allowing for different injected implementations by creating different scopes with Toothpick:
```
Scope testScope = Toothpick.openScope(Constants.TEST_SCOPE);
testScope.installModules(new GymkhanaModule(getApplicationContext()), new TestModule(getApplicationContext()));

Scope liveTestScope = Toothpick.openScope(Constants.LIVE_TEST_SCOPE);
liveTestScope.installModules(new GymkhanaModule(getApplicationContext()), new TestLiveServerModule
                (getApplicationContext()));
```

In the Motogymkhana project, there are tests against the live server, and tests that use FakeHttp to mock server data. They use different injection scopes.