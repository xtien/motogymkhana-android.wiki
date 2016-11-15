<h2>How to use Toothpick in your Android app</h2>
Include these dependencies in your build.gradle:
```
compile 'com.github.stephanenicolas.toothpick:toothpick-runtime:1.0.1
compile 'com.github.stephanenicolas.toothpick:smoothie:1.0.1
apt 'com.github.stephanenicolas.toothpick:toothpick-compiler:1.0.1
```

In your application, you activate Toothpick by opening a Scope, and installing your modules:
```
Scope appScope = Toothpick.openScope(Constants.DEFAULT_SCOPE);
appScope.installModules(new GymkhanaModule(getApplicationContext()), new LiveModule(getApplicationContext()));
```
As you see, you can install multiple modules. I use "GymkhanaModule" for most bindings, and a separate "LiveModule" for bindings that differ between the release version and unit testing. In test, a module "TestModule" is installed. 

In your Activity, you have the lines
```
scope = Toothpick.openScopes(Constants.DEFAULT_SCOPE, this);
super.onCreate(savedInstanceState);
Toothpick.inject(this, scope);
```
