# Класс EdifactMessageVisualizerCLI

Заготовка приложения командной строки для визуализации дерева сообщения на уровне сегментов и групп сегментов. Генерирует статический HTML-файл.

## Методы
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - вызывается при запуске исполняемого файла и выполняет всю работу. 

В случае, когда каталог XML-схем EDIFACT находится в локальной файловой системе и результат нужно поместить в локальную файловую систему, дополнительных действий не требуется. То есть, при использовании операторов верхнего уровня, весь код приложения выглядит так:
````
using Net.Leksi.Edifact;

await EdifactMessageVisualizerCLI.RunAsync(args);

````

Если, например, каталог XML-схем EDIFACT находится в облаке, или/и результат нужно поместить непосредственно в облако, то нужно использовать дополнительные аргументы:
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
После этого можно использовать `Uri` типа: `s3://bucket/path`. (Класс `S3FileStreamFactory` приведён для примера, его следует при необходимости реализовать самостоятельно, либо написать адаптер к какому-то существующему функционалу)

Аргумент `configApp` следует использовать, если требуется какая-то дополнительная настройка добавленной фабрики с использованием внедрённых ранее зависимостей.

## Запуск и параметры командной строки

При запуске скомпилированного приложения без параметров получим краткую инструкцию:
![2024-04-05_11-42-14](https://github.com/Leksiqq/Edifact.Net/assets/103742789/0cf60523-9518-4197-9504-4b98c6f61c85)

- `--schemas-root` - `Uri` [каталога XML-схем EDIFACT](SchemasRoot-ru).


[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactMessageVisualizerCLI-ru#%D0%BA%D0%BB%D0%B0%D1%81%D1%81-edifactmessagevisualizercli)