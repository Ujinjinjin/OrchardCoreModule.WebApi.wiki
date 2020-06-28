This section will be dedicated to the details on how to properly configure your project to use OrchardCoreModule.Api.

# General info

There are 5 major steps to add this module to your OrchardCore CMS instance:

1. Create an empty ASP.NET Core project
2. Configure project to use OrchardCore.Cms
3. Add OrchardCoreModule.WebApi as a reference to this project
4. Apply procedures scripts from Database folder
5. Enable WebApi module in OrchardCore CMS settings

## Create an empty ASP.NET Core project

Generally you can do it with `dotnet` cli tool using command `new`.

```bash
dotnet new web -n ProjectName
```

## Configure project to use OrchardCore.Cms

Open `.csproj` file of your project and add reference to `OrchardCore.Application.Cms.Targets` with version used in [OrchardCoreModule.WebApi.csproj](https://raw.githubusercontent.com/Ujinjinjin/OrchardCoreModule.WebApi/dev/Src/Module/OrchardCoreModule.WebApi/OrchardCoreModule.WebApi.csproj).

Open `Startup.cs` and fill it as shown in the example below:

```csharp
public class Startup
{
	// This method gets called by the runtime. Use this method to add services to the container.
	// For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940
	public void ConfigureServices(IServiceCollection services)
	{
		services.AddOrchardCms();
	}

	// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
	public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
	{
		if (env.IsDevelopment())
		{
			app.UseDeveloperExceptionPage();
		}

		app.UseStaticFiles();
		app.UseOrchardCore();
	}
}
```

## Add OrchardCoreModule.WebApi as a reference to the project

Open `.csproj` file of your project once again and add reference to latest version of `OrchardCoreModule.WebApi`.
