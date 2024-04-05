
# Класс EdifactMessageCustomizerCLI

Заготовка приложения командной строки для редактирования спецификации стандартного сообщения для нужд оговорённого обмена между конкретными сторонами. Сюда входит сокращение набора используемых сегментов и изменение ограничений данных.

Кастомизация осуществляется с помощью скрипта, представляющего собой XML-схему специальной структуры. [Подробнее...](CustomizerScript-ru)

При кастомизации создаётся копия оригинальной XML-схемы с добавлением заданного в скрипте суффикса к её имени, и все изменения производятся в этой копии. Таким образом, стандартная XML-схема остаётся неизменной.

## Методы
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - вызывается при запуске исполняемого файла и выполняет всю работу. 

В случае, когда каталог XML-схем EDIFACT и скрипт находятся в локальной файловой системе, дополнительных действий не требуется. То есть, при использовании операторов верхнего уровня, весь код приложения выглядит так:
````
using Net.Leksi.Edifact;

await EdifactMessageCustomizerCLI.RunAsync(args);

````

Если, например, каталог XML-схем EDIFACT или скрипт находится в облаке, то нужно использовать дополнительные аргументы:
````
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Net.Leksi.Edifact;
using Net.Leksi.Streams;

await EdifactMessageCustomizerCLI.RunAsync(args, ConfigHostBuilder);

void ConfigHostBuilder(IHostApplicationBuilder builder)
{
    builder.Services.AddKeyedSingleton<IStreamFactory, S3FileStreamFactory>("s3");
}

````
После этого можно использовать `Uri` типа: `s3://bucket/path`. (Класс `S3FileStreamFactory` приведён для примера, его следует при необходимости реализовать самостоятельно, либо написать адаптер к какому-то существующему функционалу)

Аргумент `configApp` следует использовать, если требуется какая-то дополнительная настройка добавленной фабрики с использованием внедрённых ранее зависимостей.

## Запуск и параметры командной строки

При запуске скомпилированного приложения без параметров получим краткую инструкцию:

![2024-04-04_18-59-55](https://github.com/Leksiqq/Edifact.Net/assets/103742789/9a581e9e-6d9b-4555-b210-c06326f9843f)

- `--schemas-root` - `Uri` [каталога XML-схем EDIFACT](SchemasRoot-ru).
- `--script` - `Uri` [скрипта кастомизации](CustomizerScript-ru).


[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactMessageCustomizerCLI-ru#%D0%BA%D0%BB%D0%B0%D1%81%D1%81-edifactmessagecustomizercli)