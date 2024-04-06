**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class BatchMessageHeader 

The packet session message header corresponds to the `UNH` segment.

## Properties

- `public string MessageReferenceNumber { get; set; }` - corresponds to type `0062` at position `010`. **Required**.
- `public MessageIdentification Identifier { get; }` - corresponds to type `S009` in position `020`. **Required**. (see [MessageIdentification](MessageIdentification-en))
- `public string? CommonAccessReference { get; set; }` - corresponds to type `0068` at position `030`.
- `public BatchStatusOfTransfer? StatusOfTransfer { get; set; }` - corresponds to type `S010` in position `040`. (see [BatchStatusOfTransfer](BatchStatusOfTransfer-en))
- `public identification? SubsetIdentification { get; set; }` - corresponds to type `S016` in position `050`. (see [Identification](Identification-en))
- `public identification? ImplementationGuidelineIdentification { get; set; }` - corresponds to type `S017` in position `060`. (see [Identification](Identification-en))
- `public identification? ScenarioIdentification { get; set; }` - corresponds to type `S018` in position `070`. (see [Identification](Identification-en))

[Review](Review)