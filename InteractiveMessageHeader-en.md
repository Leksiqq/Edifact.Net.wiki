**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class InteractiveMessageHeader 

The interactive session message header corresponds to the `UIH` segment.

## Properties

- `public MessageIdentification Identifier { get; }` - corresponds to type `S306` in position `010`. **Required**. (see [MessageIdentification](MessageIdentification-en))
- `public string? MessageReferenceNumber { get; set; }` - corresponds to type `0340` at position `020`.
- `public DialogueReference? DialogueReference { get; set; }` - corresponds to type `S302` in position `030`. (see [DialogueReference](DialogueReference-en))
- `public InteractiveStatusOfTransfer? StatusOfTransfer { get; set; }` - corresponds to type `S301` in position `040`. (see [InteractiveStatusOfTransfer](InteractiveStatusOfTransfer-en))
- `public DateTimeOfEvent? DateAndTimeOfInitiation { get; set; }` - corresponds to type `S300` in position `050`. (see [DateTimeOfEvent](DateTimeOfEvent-en))
- `public string? TestIndicator { get; set; }` - corresponds to type `0035` at position `060`.


[Review](Review)