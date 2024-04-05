# Класс InterchangeEventArgs
Аргумент обработчика события [InterchangeEventHandler](InterchangeEventHandler-ru) - начало или конец сессии.

## Свойства
- `public EventKind EventKind { get; }` - указание на начало или конец сессии (см. [EventKind](EventKind-ru)).
- `public InterchangeHeader? Header { get; }` - заголовок текущей сессии. В случае пакетной сессии имеет тип [BatchInterchangeHeader](BatchInterchangeHeader-ru), в случае интерактивной - [InteractiveInterchangeHeader](InteractiveInterchangeHeader-ru).


[Обзор](Обзор)