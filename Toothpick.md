<h2>How to use Toothpick in your Android app</h2>
Include these dependencies in your build.gradle:
```
compile 'com.github.stephanenicolas.toothpick:toothpick-runtime:1.0.1
compile 'com.github.stephanenicolas.toothpick:smoothie:1.0.1
apt 'com.github.stephanenicolas.toothpick:toothpick-compiler:1.0.1
```

In your application class, you activate Toothpick by opening a Scope, and installing your modules:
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
This makes Toothpick go through your Activity, find members that are annotated with `@Inject` and inject implementations for those members as specified by the bindings in your Module files. Those implementations need to have an empty constructor or a constructor annotated with `@Inject`. If the injected implementations have members annotated with `@Inject` themselves, Toothpick injects those too. 

Don't forget to add
```
Toothpick.closeScope(this);
```
to the onDestroy method of your activity. Omitting this will give you a memory leak. 

There are two ways to inject implementations into your classes. One is by annotating your members with `@Inject`. The other is by putting the classes you want to inject in the constructor of your class and annotate the constructor with `@Inject`. You need to do it this way if you need a class implementation in the constructor. 


There is a special case for cyclic injection. In the app, you can see that Ridermanager has SettingsManager injected, and SettingsManager has RiderManager injected. Without a special provision, this would make Toothpick cycle through these injections forever. If you replace
```
@Inject
protected RiderManager riderManager;
```
by
```
@Inject
protected Lazy<RiderManager> riderManager;
```
Toothpick now does "lazy injection", that is, it first injects an instance and only when it's used, it injects its dependencies. Be careful with this and avoid it if possible. Also, you cannot use lazy injection on constructor injection as far as I know. 

Not all classes are members of activities or fragments or members of members. Sometimes it is convenient to inject dependencies into those classes as well. You can do that in the same way as you inject members in an Actiivty. Just include
```
scope = Toothpick.openScopes(Constants.DEFAULT_SCOPE, this);
Toothpick.inject(this, scope);
```
in the constructor of your class. In the Motogymkhana app, this is done in TotalsListAdapter. TotalsListAdapter has a constructor that passes the current Activity, so it can't do the "ordinary" injection. The Collection of Riders could be removed from the constructor, if we have the adapter make the API call itself. 

<h3>Scopes</h3>
The Motogymkhana app uses only one Scope. You can have multiple scopes for different sections of your app, or for different Activities. For each Scope you can define separate bindings in a Module file for that scope. See [[here|https://github.com/stephanenicolas/toothpick/wiki/Scopes]].
You can select a Scope via an annotation, like when you use the `@Singeton` annotation on your class, Toothpick will create only one instance for that class. More info [[here|https://github.com/stephanenicolas/toothpick/wiki/Scoped-&-Unscoped%20Bindings]].

<h3>Testing</h3>
If you want to inject dependencies into your unit tests, add 
```
testApt 'com.github.stephanenicolas.toothpick:toothpick-compiler:1.0.1
```
to your gradle build file. This will make ToothPick's annotation processor pick up your tests for injection. Use `androidTestApt` for Android instrumentation tests.