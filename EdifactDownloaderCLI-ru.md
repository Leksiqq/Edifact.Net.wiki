# Класс EdifactDownloaderCLI 

Заготовка приложения командной строки для загрузки спецификаций с сайта [UNECE](https://unece.org/) с преобразованием их в набор XML-схем, которые в дальнейшем используются как в качестве грамматики, так и для проверки ограничений данных и структуры для транслятора между форматами. 

## Методы
- `public static async Task RunAsync(string[] args, Action<IHostApplicationBuilder>? configHostBuilder = null, Action<IServiceProvider>? configApp = null)` - вызывается при запуске исполняемого файла и выполняет всю работу. В случае формирования рабочей среды в локальной файловой системе дополнительных действий не требуется. То есть, при использовании операторов верхнего уровня, весь код приложения выглядит так:
````
using Net.Leksi.Edifact;

await EdifactDownloaderCLI.RunAsync(args);

````