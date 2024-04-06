# Класс MessageIdentification 

Класс, соответствующий системным композитным типам `S009`, `S306`, также используется для комбинации компонентов `0038`, `0051` и `S008` сегмента `UNG` (заголовок функциональной группы). В описании свойств типы перечислены в том же порядке.

## Свойства

- `public string Type { get; set; }` - соответствует типам `0065`, `0065`, `0038`. **Обязательное** для `S009`, `S306`.
- `public string? VersionNumber { get; set; }` - соответствует типу `0052`. **Обязательное** для `S009`, `S306`.
- `public string? ReleaseNumber { get; set; }` - соответствует типу `0054`. **Обязательное** для `S009`, `S306`.
- `public string? ControllingAgencyCoded { get; set; }` - соответствует типу `0051`. **Обязательное** для `S009`, `S306`.
- `public string? AssociationAssignedCode { get; set; }` - соответствует типу `0057`.
- `public string? CodeListDirectoryVersionNUmber { get; set; }` - соответствует типам `0110`, не используется, не используется.
- `public string? MessageTypeSubfunctionIdentification { get; set; }` - соответствует типам `0113`, `0113`, не используется.

[Обзор](Обзор)