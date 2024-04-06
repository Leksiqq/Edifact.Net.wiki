**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class BatchInterchangeHeader 

The packet session header corresponds to the `UNB` segment.

## Properties

- `public SyntaxIdentifier SyntaxIdentifier { get; }` - corresponds to type `S001` in position `010`. **Required**. (see [SyntaxIdentifier](SyntaxIdentifier-en))
- `public PartyIdentification Sender { get; }` - corresponds to type `S002` in position `020`. **Required**. (see [PartyIdentification](PartyIdentification-en))
- `public PartyIdentification Recipient { get; }` - corresponds to type `S003` in position `030`. **Required**. (see [PartyIdentification](PartyIdentification-en))
- `public DateTimeOfEvent DateAndTimeOfPreparation { get; }` - corresponds to type `S004` in position `040`. **Required**. (see [DateTimeOfEvent](DateTimeOfEvent-en))
- `public string ControlReference { get; set; }` - corresponds to type `0020` at position `050`. **Required**.
- `public ReferenceOrPasswordDetails? RecipientReferencePasswordDetails { get; set; }` - corresponds to type `S005` in position `060`. (see [ReferenceOrPasswordDetails](ReferenceOrPasswordDetails-en))
- `public string? ApplicationReference { get; set; }` - corresponds to type `0026` at position `070`.
- `public string? PriorityCode { get; set; }` - corresponds to type `0029` at position `080`.
- `public string? AcknowledgmentRequest { get; set; }` - corresponds to type `0031` at position `090`.
- `public string? AgreementIdentifier { get; set; }` - corresponds to type `0032` at position `100`.
- `public string? TestIndicator { get; set; }` - corresponds to type `0035` at position `110`.

[Review](Review)