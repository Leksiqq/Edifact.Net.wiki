# Каталог XML-схем

Все действия требуют задания в опциях вызова указания каталога, содержащего XML-схемы. Он может быть размещён локально или нет. Для доступа необходимо реализовать интерфейс `IStreamFactory` из пакета [Net.Leksi.Streams.Abstraction](https://www.nuget.org/packages/Net.Leksi.Streams.Abstraction/) и подключить его с ключом, соответствующим схеме Uri в конфигурации сервисов приложения. Для локальных файлов такая реализация [LocalFileStreamFactory](LocalFileStreamFactory-ru) входит в данную библиотеку.

### Пример
````
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);
...
// for local file
builder.Services.AddKeyedSingleton<IStreamFactory, LocalFileStreamFactory>("file");
// for Amazon s3 (not included, implement it yourself)
builder.Services.AddKeyedSingleton<IStreamFactory, S3StreamFactory>("s3"); 
...
IHost host = builder.Build();
await host.RunAsync();


````


При трансляции из EDIFACT в XML каждое сообщение записывается в виде XML-документа в отдельный поток. Структура этого документа удовлетворяет XML-схеме, соответствующей этому сообщению. Кастомизированные схемы содержатся в файлах, отличающихся от стандартных наличием суффикса, заданного при кастомизации ([EdifactMessageCustomizer](EdifactMessageCustomizer-ru)). Для использования кастомизированной схемы при вызове трансляторов в опциях задаётся соответствие суффикса типу сообщения. Подробнее об этом в описаниях классов опций: [EdifactBuilderOptions](EdifactBuilderOptions-ru), [EdifactParserOptions](EdifactParserOptions-ru), [EdifactMessageVisualizerOptions](EdifactMessageVisualizerOptions-ru).

**Редактировать схемы вручную не приветствуется.**

[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/SchemasRoot-ru#%D0%BA%D0%B0%D1%82%D0%B0%D0%BB%D0%BE%D0%B3-xml-%D1%81%D1%85%D0%B5%D0%BC)
