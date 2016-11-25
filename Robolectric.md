[Robolectric](http://robolectric.org/) is a library that makes unit testing on Android easier. The main advantage of Robolectric is that it gives you a mock Context instance that you can inject in your tests, both in unit tests and in android instrumentation tests.

In order to inject dependencies with Robolectric, you extend the RobolectricTestRunner and override the prepareTest method, like so:
```
public class RoboInjectedTestRunner extends RobolectricTestRunner {

    public RoboInjectedTestRunner(Class<?> testClass) throws InitializationError {
        super(testClass);
    }

    @SuppressWarnings("rawtypes")
    @Override
    protected Class<? extends TestLifecycle> getTestLifecycleClass() {
        return TestLifeCycleWithInjection.class;
    }

    public static class TestLifeCycleWithInjection extends DefaultTestLifecycle {

        @Override
        public void prepareTest(Object test) {
            Application application = RuntimeEnvironment.application;
            Scope scope = Toothpick.openScope(Constants.DEFAULT_SCOPE);
            scope.installModules(new MyModule(application), new TestModule(application));
            Toothpick.inject(test, scope);
        }
    }
 ....
}
```

You also may need to override the getAppManifest method:
```
   protected AndroidManifest getAppManifest(Config config) {

        if (config.constants() == Void.class) {
            throw new RuntimeException("No \'constants\' field in @Config annotation!");

        } else {
            String type = getType(config);
            String flavor = getFlavor(config);
            String packageName = getPackageName(config);

            FileFsFile res;
            if (FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "res", "merged"}).exists()) {
                res = FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "res", "merged", flavor, type});
            } else if (FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "res"}).exists()) {
                res = FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "res", flavor, type});
            } else {
                res = FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "bundles", flavor, type, "res"});
            }

            FileFsFile assets;
            if (FileFsFile.from(new String[]{TestConstants.ROBO_ASSETS_DIR, type, "assets"}).exists()) {
                assets = FileFsFile.from(new String[]{TestConstants.ROBO_ASSETS_DIR, type, "assets"});
            } else {
                assets = FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "bundles", flavor, type, "assets"});
            }

            FileFsFile manifest;
            if (FileFsFile.from(new String[]{"build/intermediates", "manifests"}).exists()) {
                manifest = FileFsFile.from(new String[]{"build/intermediates", "manifests", "full", flavor, type,
                        "AndroidManifest.xml"});
            } else {
                manifest = FileFsFile.from(new String[]{TestConstants.ROBO_BASE_DIR, "manifests", "full", flavor, type,
                        "AndroidManifest.xml"});
            }

            return new AndroidManifest(manifest, res, assets, packageName);
        }
    }
```

so Robolectric will find manifest, resources and assets in the right place. 

In the latest versions of Android Studio, the assets aren't packaged the way they used to be. I now get the assets for Robolectric via the src folder. 
```
public static final String ROBO_BASE_DIR = "build/intermediates";
public static final String ROBO_ASSETS_DIR = "src";
```
