# Класс GroupEventArgs 
Аргумент обработчика события [GroupEventHandler](GroupEventHandler-ru) - начало или конец функциональной группы.

## Свойства
- `public EventKind EventKind { get; internal set; }` - указание на начало или конец функциональной группы (см. [EventKind](EventKind-ru)).
- `public GroupHeader? Header { get; internal set; }` - заголовок текущей функциональной группы.


[Обзор](Обзор)