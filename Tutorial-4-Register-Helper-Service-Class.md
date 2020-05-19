

# Register Helper Service Class

To make use of client-callable wrappers, you must register them during startup—i.e., by adding code like the following to the StartupCustom.dbl file. In this example, `ExternalCallContext` is registered because that is the name used for the client-callable wrapper examples in this topic. Replace it with the name of your client-callable wrappers.

``` 
public partial class Startup

        partial method ConfigureServicesCustom, void
            services, @IServiceCollection 
        proc
                data contextPool,@ExternalContextPool<ExternalCallContext>, new ExternalContextPool<ExternalCallContext>(Environment.GetEnvironmentVariable("SYNERGYDE64") + "dbl\bin\dbs.exe", 'TraditionalBridge.Test.dbr', Path.GetFullPath(Path.Combine(solutionDir ?? (currentDirectory + "..\..\..\..\..\"), "TestDir")), ^null, 4, true) 

                services.AddSingleton<IContextFactory<ExternalCallContext>>(contextPool)
                services.AddContextPool<ExternalCallContext>()
        endmethod
endclass
```

This code is called by generated code from Startup.dbl.
