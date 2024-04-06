# Класс PartyIdentification 

Класс, соответствующий системным композитным типам `S002`, `S003`, `S006`, `S007`. В описании свойств типы перечислены в том же порядке.

## Свойства

- `public string Identification { get; set; }` - соответствует типам `0004`, `0010`, `0040`, `0044`. **Обязательное**.
- `public string? CodeQualifier { get; set; }` - соответствует типу `0007`.
- `public string? InternalIdentification { get; set; }` - соответствует типам `0008`, `0014`, не используется, не используется. 
- `public string? InternalSubIdentification { get; set; }` - соответствует типам `0042`, `0046`, не используется, не используется. 

[Обзор](Обзор)