**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class EdifactBuilderOptions

Translator options class from XML to EDIFACT.

## Properties

- `public string? SchemasUri { get; set; }` - `Uri`-string [EDIFACT XML schema directory](SchemasRoot-en).
- `public Encoding? Encoding { get; set; } = Encoding.UTF8;` - encoding of the output stream, which will be used if it is not possible to calculate the encoding from the session header.
- `public bool? IsStrict { get; set; }` - an indication of the strict compliance of the input XML message files with the XML schema.
- `public Dictionary<string, string>? MessagesSuffixes { get; set; }` - an indication of the need to use customized versions of message types with the specified suffixes. Keys are message types, values are suffixes. For example:
````
...
options.MessagesSuffixes = new Dictionary<string, string>()
{
     {"IFCSUM", ".2"},
     {"IFTMBF", ".bestPartner"},
};
...
````
- `public Stream? Output { get; set; }` - output stream of session data.

Below are properties that do not need to be touched, since standard values are already assigned there. But purely theoretically they can be redefined.
- `public char SegmentPartsSeparator { get; set; } = '+';`
- `public char ComponentPartsSeparator { get; set; } = ':';`
- `public char DecimalMark { get; set; } = '.';`
- `public char ReleaseCharacter { get; set; } = '?';`
- `public char SegmentTerminator { get; set; } = '\'';`
- `public string? SegmentsSeparator { get; set; } = Environment.NewLine;`

[Review](Review) | [Back to top](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactBuilderOptions-en#class-edifactbuilderoptions)