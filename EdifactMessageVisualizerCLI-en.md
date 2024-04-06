**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class EdifactMessageVisualizerCLI

A command line application template for visualizing the message tree at the level of segments and segment groups. Generates a static HTML file.

## Methods
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - called when the executable starts and does all the work.

In the case where the EDIFACT XML Schema directory is located on the local file system and the result needs to be placed on the local file system, no additional action is required. That is, when using top-level operators, the entire application code looks like this:
````
using Net.Leksi.Edifact;

await EdifactMessageVisualizerCLI.RunAsync(args);

````

If, for example, the EDIFACT XML schema directory is located in the cloud, and/or the result needs to be placed directly in the cloud, then additional arguments must be used:
````
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Net.Leksi.Edifact;
using Net.Leksi.Streams;

await EdifactMessageVisualizerCLI.RunAsync(args, ConfigHostBuilder);

void ConfigHostBuilder(IHostApplicationBuilder builder)
{
     builder.Services.AddKeyedSingleton<IStreamFactory, S3FileStreamFactory>("s3");
}

````
After this, you can use a `Uri` like: `s3://bucket/path`. (The `S3FileStreamFactory` class is given as an example; if necessary, you should implement it yourself, or write an adapter to some existing functionality)

The `configApp` argument should be used if any additional configuration of the added factory is required using previously injected dependencies.

## Launch and command line options

When running a compiled application without parameters, we get brief instructions:
![2024-04-05_11-42-14](https://github.com/Leksiqq/Edifact.Net/assets/103742789/0cf60523-9518-4197-9504-4b98c6f61c85)

- `--schemas-root` - `Uri` [EDIFACT XML schema directory](SchemasRoot-en).
- `--message` - EDIFACT message type, for example, IFCSUM.
- `--directory` - EDIFACT message directory, for example, D97B.
- `--output` - `Uri` of the output HTML file.
- `--control-agency` - code of the controlling agency, in this case it is UN, the parameter can not be used.
- `--suffix` - used to render a custom XML schema with the specified suffix. If missing, renders a standard XML schema.
- `--page-width` - width in characters of the generated text, default 80.

Let's visualize standard and custom XML schemas for the IFCSUM message from the D97B directory:
![2024-04-05_11-56-12](https://github.com/Leksiqq/Edifact.Net/assets/103742789/87af179c-bc72-4871-9029-410f6a1a5ddd)

As a result we get:
- [visualization of standard IFCSUM:D:97B:UN](https://leksiqq.github.io/Edifact/IFCSUM.html)
- [visualization of customized IFCSUM:D:97B:UN](https://leksiqq.github.io/Edifact/IFCSUM.2.html)



[Review](Review) | [To the top of the page](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactMessageVisualizerCLI-en#class-edifactmessagevisualizercli)