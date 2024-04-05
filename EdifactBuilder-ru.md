# Класс EdifactBuilder

Класс транслятора из XML в EDIFACT. При использовании должен быть зарегистрирован в качестве сервиса в системе внедрения зависимостей. Также ожидает, что зарегистрирован интерфейс [Net.Leksi.IStreamFactory](IStreamFactory-ru).


## Методы

- `public async Task BeginInterchangeAsync(EdifactBuilderOptions options, InterchangeHeader header)` - открывает сессию в соответствии с опциями, установленными в [EdifactBuilderOptions](EdifactBuilderOptions-ru) `options` и заполненными необходимыми полями `header`, который в случае пакетной сессии должен иметь тип [BatchInterchangeHeader](BatchInterchangeHeader-ru), в случае интерактивной - [InteractiveInterchangeHeader](InteractiveInterchangeHeader-ru).
- `public async Task BeginGroupAsync(GroupHeader header)` - открывает функциональную группу в соответствии с заполненными необходимыми полями [GroupHeader](GroupHeader-ru) `header`. Применяется в случаях, когда сценарий обмена это подразумевает.
- `public async Task DeliverMessageAsync(MessageHeader header, Stream input)` - передаёт сообщение, в соответствии с установленными свойствами `header`, который в случае пакетной сессии должен иметь тип [BatchMessageHeader](BatchMessageHeader-ru), в случае интерактивной - [InteractiveMessageHeader](InteractiveMessageHeader-ru). Поток `input` должен содержать XML-файл, соответствующий структуре [XML-документа EDIFACT](XMLDocuments-ru) и отвечать XML-схеме типа сообщения, указанного в `header` с учётом возможного применения кастомизированной версии, если это задано в свойстве `MessagesSuffixes` опций, переданных при открытии сессии.
- `public async Task EndGroupAsync()` - закрывает открытую в данный момент функциональную группу.
- `public async Task EndInterchangeAsync()` - закрывает текущую сессию.

[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/XMLDocuments-ru#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-xml-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)