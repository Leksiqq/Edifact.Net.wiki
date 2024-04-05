# Класс EdifactBuilder

Класс транслятора из XML в EDIFACT. При использовании должен быть зарегистрирован в качестве сервиса в системе внедрения зависимостей. Также ожидает, что зарегистрирован интерфейс [Net.Leksi.IStreamFactory](IStreamFactory-ru).


## Методы

- `public async Task BeginInterchangeAsync(EdifactBuilderOptions options, InterchangeHeader header)` - открывает сессию в соответствии с опциями, установленными в [EdifactBuilderOptions](EdifactBuilderOptions-ru) `options` и заполненными необходимыми полями `header`, который в случае пакетной сессии должен иметь тип [BatchInterchangeHeader](BatchInterchangeHeader-ru), в случае интерактивной - [InteractiveInterchangeHeader](InteractiveInterchangeHeader-ru).
- `public async Task BeginGroupAsync(GroupHeader header)` - открывает функциональную группу в соответствии с заполненными необходимыми полями [GroupHeader](GroupHeader-ru) `header`. Применяется в случаях, когда сценарий обмена это подразумевает.
- `public async Task DeliverMessageAsync(MessageHeader header, Stream input)` - передаёт сообщение, в соответствии с установленными свойствами `header`, который в случае пакетной сессии должен иметь тип [BatchMessageHeader](BatchMessageHeader-ru), в случае интерактивной - [InteractiveMessageHeader](InteractiveMessageHeader-ru). Поток `input` должен содержать XML-файл, соответствующий структуре [XML-документа EDIFACT](XMLDocuments-ru) и отвечать XML-схеме типа сообщения, указанного в `header` с учётом возможного применения кастомизированной версии, если это задано в свойстве `MessagesSuffixes` опций, переданных при открытии сессии.
- `public async Task EndGroupAsync()` - закрывает открытую в данный момент функциональную группу.
- `public async Task EndInterchangeAsync()` - закрывает текущую сессию.

[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactBuilder-ru#%D0%BA%D0%BB%D0%B0%D1%81%D1%81-edifactbuilder)