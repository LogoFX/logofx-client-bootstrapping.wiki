One of the crucial elements of successful application is how it takes off. There are usually lots of concerns to be addressed during application's launch: correct dependencies' composition, loading optional modules, getting initial data from the server. There are several stages that tend to pop quite frequently and they are addressed in this package.

The package is based on **Caliburn.Micro** excellent framework but can also be adapted to be used with any other client-side framework.

The most simple way to use the package would be to first inherit from the bootstrapper:
```
public class AppBootstrapper : BootstrapperContainerBase<ExtendedSimpleContainerAdapter>.WithRootObject<ShellViewModel>
    {
        public AppBootstrapper(ExtendedSimpleContainerAdapter containerAdapter) 
            : base(containerAdapter)
        {
        }              
    }
```

As you can see here you can specify the ioc container type and, optionally, the root view model of the application.
This statement only defines the required functionality and doesn't initialize the bootstrapper - no logic in the constructor here!
To start the bootstrapping process simply call the ```.Initalize()``` method.
```
var bootstrapper = new AppBootstrapper(new UnityContainerAdapter());
bootstrapper.Initialize();
```
These line can be put anywhere at the beginning of the application. Usually they're added inside the constructor of ```App``` object.

```
 partial class App
    {
        public App()
        {            
            var bootstrapper = new AppBootstrapper(new UnityContainerAdapter());
            bootstrapper.UseResolver().UseShared().Initialize();            
        }
    }
```

