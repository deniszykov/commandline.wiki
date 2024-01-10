You can run your command line application within the [.NET Generic Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-5.0). 
For this you need a Nuget package:
```
Install-Package deniszykov.CommandLine.Hosted
```
And the following application startup code:
```csharp
internal class Program
{
    private static async Task Main(string[] args)
    {
        await CreateHostBuilder(args).Build().RunAsync();
    }

    private static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)

        .ConfigureServices((context, services) => {
            // un-comment if you want to configure CommandLine from appsettings.json file
            // services.Configure<CommandLineConfiguration>(context.Configuration.GetSection("CommandLine"));
        })

        .ConfigureCommandLineHost(args, builder => {
            builder.Use<Program>();
        });
}
```