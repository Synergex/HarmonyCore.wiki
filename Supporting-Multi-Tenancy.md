Multi-Tenancy is when you have multiple customers or multiple separate customer sites being served from the same url. These different customers or sites may share some or all of their data files but you will need a way to distinguish requests for one customer/site from another. 

This is a straightforward process involving a limited amount of project customization. If you're using the HarmonyCore project templates and have not already created a StartupCustom.dbl inside the Services project, start by creating that. This file is generally used to implement the partial methods that are referenced inside the generated Startup.dbl. Once you have a StartupCustom.dbl, you will need it to contain something like the following.
```
import Harmony.AspNetCore.Context
import Harmony.Core.Interface
import Harmony.Core
import Harmony.Core.FileIO
import Microsoft.AspNetCore.Builder
import Microsoft.AspNetCore.Hosting
import Microsoft.AspNetCore.Http
import Microsoft.Extensions.Primitives
import Microsoft.Extensions.DependencyInjection
import Microsoft.Extensions.DependencyInjection.Extensions
import System.Linq
namespace Services

	public partial class Startup

		partial method ConfigureServicesCustom, void
			services, @IServiceCollection 
		proc
		endmethod

		partial method ConfigureCustom, void
			required in app, @IApplicationBuilder
			required in env, @IHostingEnvironment
		proc
		endmethod
	endclass

endnamespace
```

Inside Configure Custom, you will need a call to the `UseMultiTenancy` extension method. This will add our multi-tenancy middleware to the asp.net core processing pipeline. 

```
app.UseMultiTenancy(GetTenantId)
```

GetTenantId is intended to be the name of a method you implement that determines which customer/site this request is intended for. Below is a simple example implementation that discriminates using the `x-tenant-id` http header.

```
private method GetTenantId, @string
	httpCtx, @HttpContext
proc
	data headers, StringValues
	if(httpCtx.Request.Headers.TryGetValue("X-TENANT-ID", headers) && headers.Count == 1) then
	begin
		mreturn headers.ToArray().First()
	end
	else
		mreturn String.Empty
endmethod
```

This could be enhanced to look at some property of the request url, a cookie, or something stored inside the users authentication information. whatever the source of this information, if it is returned from GetTenantId it will be stored and made available to all running code associated with this async context. Effectively this means anywhere in the request processing pipeline for this request.

Now that we have the tenant-id available to the rest of our code, we need to make sure the EF provider ends up choosing the right data file. This is accomplished by replacing the HarmonyCore default implementation of `IFileChannelManager` with your own. There are base classes designed to make this easy. If you also need to support IOHooks you will inherit from `HookableFileChannelManager`, otherwise you will inherit from `FileChannelManager`. For brevity we're only going to show examples from `FileChannelManager` here, but the methods being overridden will be identical between them.

```
import Harmony.Core.FileIO
import Harmony.AspNetCore
namespace Services
	public class CustomFileSpecResolver extends FileChannelManager
		public override method GetChannel, int
			required in fileName, @string
			required in openMode, FileOpenMode
		proc
			data newFileName = fileName
			if(fileName == "DAT:custmas.ism")
				newFileName = MultiTenantProvider.TenantId + ":custmas.ism"

			mreturn parent.GetChannel(newFileName,openMode)
		endmethod
	endclass
endnamespace
```

In the preceding Snippet we're intercepting the filename before it gets passed to open. If the file is one we care about, it will have its logical reset to instead be the tenant-id that was set earlier in the request pipeline. You will almost certainly need to change this to handle your specific environment.

Now that we have a custom implementation for `IFileChannelManager` we need to register it for dependency injection. This is done inside the `ConfigureServicesCustom` method we created earlier inside StartupCustom.dbl. All that needs to be added is the following line.
```
services.AddSingleton<IFileChannelManager, CustomFileSpecResolver>()
```
This will replace the default `FileChannelManager` with `CustomFileSpecResolver` and now you can support multiple sites or customers within the same web service. If there are security concerns you should either disallow users from directly specifying their tenant-id or validate it using their authentication/authorization data contained in the HttpContext.