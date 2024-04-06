# Класс InteractiveMessageHeader 

Заголовок сообщения интерактивной сессии, соответствует сегменту `UIH`.

## Свойства

- `public MessageIdentification Identifier { get; }` - соответствует типу `S306` в позиции `010`. **Обязательное**. (см. [MessageIdentification](MessageIdentification-ru))
- `public string? MessageReferenceNumber { get; set; }` - соответствует типу `0340` в позиции `020`.
- `public DialogueReference? DialogueReference { get; set; }` - соответствует типу `S302` в позиции `030`. (см. [DialogueReference](DialogueReference-ru))
- `public InteractiveStatusOfTransfer? StatusOfTransfer { get; set; }` - соответствует типу `S301` в позиции `040`. (см. [InteractiveStatusOfTransfer](InteractiveStatusOfTransfer-ru))
- `public DateTimeOfEvent? DateAndTimeOfInitiation { get; set; }` - соответствует типу `S300` в позиции `050`. (см. [DateTimeOfEvent](DateTimeOfEvent-ru))
- `public string? TestIndicator { get; set; }` - соответствует типу `0035` в позиции `060`.


[Обзор](Обзор)