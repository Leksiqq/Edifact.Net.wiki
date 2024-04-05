# Класс MessageEventArgs 
Аргумент обработчика события [MessageEventHandler](MessageEventHandler-ru) - начало или конец сообщения.

## Свойства
- `public EventKind EventKind { get; }` - указание на начало или конец сообщения (см. [EventKind](EventKind-ru)).
- `public MessageHeader? Header { get; }` - заголовок текущей сообщения. В случае пакетной сессии имеет тип [BatchMessageHeader](BatchInterchangeHeader-ru), в случае интерактивной - [InteractiveMessageHeader](InteractiveMessageHeader-ru).




[Обзор](Обзор)