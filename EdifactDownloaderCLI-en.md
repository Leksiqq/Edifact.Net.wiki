**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class EdifactDownloaderCLI

Preparing a command line application for downloading specifications from [UNECE](https://unece.org/) and converting them into a set of XML schemas, which are then used both as a grammar and to check data constraints and structure for the translator between formats.

## Methods
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - called when the executable starts and does all the work.

If the working environment is created on a local file system, no additional actions are required. That is, when using top-level operators, the entire application code looks like this:
````
using Net.Leksi.Edifact;

await EdifactDownloaderCLI.RunAsync(args);

````

If, for example, you want to deploy a working environment directly in the cloud, then you need to use additional arguments:
````
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Net.Leksi.Edifact;
using Net.Leksi.Streams;

await EdifactDownloaderCLI.RunAsync(args, ConfigHostBuilder);

void ConfigHostBuilder(IHostApplicationBuilder builder)
{
     builder.Services.AddKeyedSingleton<IStreamFactory, S3FileStreamFactory>("s3");
}

````
After this, you can use a `Uri` like: `s3://bucket/path`. (The `S3FileStreamFactory` class is given as an example; if necessary, you should implement it yourself, or write an adapter to some existing functionality)

The `configApp` argument should be used if any additional configuration of the added factory is required using previously injected dependencies.

## Launch and command line options

When running a compiled application without parameters, we get brief instructions:
![2024-04-06_14-19-17](https://github.com/Leksiqq/Edifact.Net/assets/103742789/b4129ccc-32dd-43fb-b338-9d4707f1b6c3)

- `--schemas-root` - `Uri` [EDIFACT XML schema directory](SchemasRoot-en).
- `--message` - the type of message whose specification you want to receive; if you use `#` instead of type, then no type will be loaded, but service schemas will be installed; If you do not use this parameter, all types of messages will be loaded.
- `--directories` - one or more directories. As a rule, if you want to load a message of one type from one directory, you need to specify it.
- `--namespace` - specifies the target namespace for all XML schemas. If the parameter is not used, the default namespace is set: `http://leksi.net/EDIFACT`. During subsequent loads, this parameter is ignored and the initially specified one is used.
- `--temp-folder` - specifies the directory in the local file system where intermediate operations on files are performed. Typically you do not need to set this parameter; the default is to use the system temporary directory.
- `--connection-timeout` - sets the acceptable delay for the web client, by default 100 seconds.
- `--proxy` - sets the `Url` of the proxy server if necessary.

As a demonstration, let's install the `IFCSUM` message specification from the `D97B` directory:
![2024-04-04_17-22-44](https://github.com/Leksiqq/Edifact.Net/assets/103742789/335920b9-1be6-4ca4-913d-44c5d030eaf8)

[Review](Review) | [To the top of the page](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactDownloaderCLI-en#class-edifactdownloadercli)