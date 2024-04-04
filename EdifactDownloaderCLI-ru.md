
# Класс EdifactDownloaderCLI 

Заготовка приложения командной строки для загрузки спецификаций с сайта [UNECE](https://unece.org/) с преобразованием их в набор XML-схем, которые в дальнейшем используются как в качестве грамматики, так и для проверки ограничений данных и структуры для транслятора между форматами. 

## Методы
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - вызывается при запуске исполняемого файла и выполняет всю работу. 

В случае формирования рабочей среды в локальной файловой системе дополнительных действий не требуется. То есть, при использовании операторов верхнего уровня, весь код приложения выглядит так:
````
using Net.Leksi.Edifact;

await EdifactDownloaderCLI.RunAsync(args);

````

Если, например, требуется развернуть рабочую среду непосредственно в облаке, то нужно использовать дополнительные аргументы:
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
После этого можно использовать `Uri` типа: `s3://bucket/path`. (Класс `S3FileStreamFactory` приведён для примера, его следует при необходимости реализовать самостоятельно, либо написать адаптер к какому-то существующему функционалу)

Аргумент `configApp` следует использовать, если требуется какая-то дополнительная настройка добавленной фабрики с использованием внедрённых ранее зависимостей.

## Запуск и параметры командной строки

При запуске скомпилированного приложения без параметров получим краткую инструкцию:
![2024-04-04_16-18-16](https://github.com/Leksiqq/Edifact.Net/assets/103742789/d08368d5-776c-42b3-a746-6e6a84db5696)


[Обзор](Обзор)