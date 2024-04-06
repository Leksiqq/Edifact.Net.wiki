**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class EdifactParserOptions

EDIFACT to XML translator options class.

## Properties

- `public string? SchemasUri { get; set; }` - `Uri`-string [EDIFACT XML schema directory](SchemasRoot-en).
- `public Encoding? Encoding { get; set; } = Encoding.UTF8;` - encoding of the input stream that will be used if it is not possible to calculate the encoding from the session header.
- `public bool? IsStrict { get; set; }` - an indication of strict adherence to the rules of the EDIFACT format.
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
- `public Stream? Input { get; set; }` - session input data stream.
- `public int? BufferSize { get; set; }` - optional parameter, the size of the internal tokenizer buffer. Possibly affects broadcast speed.

[Review](Review) | [Back to top](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactParserOptions-en#class-edifactparseroptions)