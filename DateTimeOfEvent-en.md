**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class DateTimeOfEvent 

Class corresponding to system composite types `S004`, `S300`. In the property descriptions, the types are listed in the same order.

## Properties

- `public string? Date { get; set; }` - corresponds to types `0017`, `0338`. **Required** for `S004`.
- `public string? Time { get; set; }` - corresponds to types `0019`, `0314`. **Required** for `S004`.
- `public string? UtcOffset { get; set; }` - corresponds to types *not used*, `0336`.

## Constructors
- `public DateTimeOfEvent()` - creates an instance based on the current moment.
- `public DateTimeOfEvent(DateTime dateTime)` - creates an instance based on the argument.

## Methods
- `public void Set(DateTime dateTime)` - sets values based on an argument.
- `public DateTime ToDateTime()` - returns a value of type `DateTime`.

[Review](Review)