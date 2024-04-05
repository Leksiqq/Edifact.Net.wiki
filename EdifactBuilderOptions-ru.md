# Класс EdifactBuilderOptions 

Класс опций транслятора из XML в EDIFACT.

## Свойства

- `public string? SchemasUri { get; set; }`
- `public Encoding? Encoding { get; set; } = Encoding.UTF8;`
- `public bool? IsStrict { get; set; }`
- `public Dictionary<string, string>? MessagesSuffixes { get; set; }`
- `public Stream? Output { get; set; }`
- `public char SegmentPartsSeparator { get; set; } = '+';`
- `public char ComponentPartsSeparator { get; set; } = ':';`
- `public char DecimalMark { get; set; } = '.';`
- `public char ReleaseCharacter { get; set; } = '?';`
- `public char SegmentTerminator { get; set; } = '\'';`
- `public string? SegmentsSeparator {  get; set; } = Environment.NewLine;`

[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactParserOptions-ru#%D0%BA%D0%BB%D0%B0%D1%81%D1%81-edifactparseroptions)