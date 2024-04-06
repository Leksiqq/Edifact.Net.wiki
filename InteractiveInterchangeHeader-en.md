**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class InteractiveInterchangeHeader

The interactive session header corresponds to the `UIB` segment.

## Properties

- `public SyntaxIdentifier SyntaxIdentifier { get; }` - corresponds to type `S001` in position `010`. **Required**. (see [SyntaxIdentifier](SyntaxIdentifier-en))
- `public DialogueReference? DialogueReference { get; set; }` - corresponds to type `S302` in position `020`. (see [DialogueReference](DialogueReference-en))
- `public TransactionReference? TransactionReference { get; set; }` - corresponds to type `S303` in position `030`. (see [TransactionReference](TransactionReference-en))
- `public identification? ScenarioIdentification { get; set; }` - corresponds to type `S018` at position `040`. (see [Identification](Identification-en))
- `public identification? DialogueIdentification { get; set; }` - corresponds to type `S305` in position `050`. (see [Identification](Identification-en))
- `public PartyIdentification? Sender { get; set; }` - corresponds to type `S002` in position `060`. (see [PartyIdentification](PartyIdentification-en))
- `public PartyIdentification? Recipient { get; set; }` - corresponds to type `S003` in position `070`. (see [PartyIdentification](PartyIdentification-en))
- `public DateTimeOfEvent? DateAndTimeOfInitiation { get; set; }` - corresponds to type `S300` in position `080`. (see [DateTimeOfEvent](DateTimeOfEvent-en))
- `public string? DuplicateIndicator { get; set; }` - corresponds to type `0325` at position `090`.
- `public string? TestIndicator { get; set; }` - corresponds to type `0035` at position `100`.

[Review](Review)