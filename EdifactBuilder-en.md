**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class EdifactBuilder 

Translator class from XML to EDIFACT. When used, must be registered as a service in the dependency injection system. Also expects that the interface [Net.Leksi.IStreamFactory](IStreamFactory-en) is registered.


## Methods

- `public async Task BeginInterchangeAsync(EdifactBuilderOptions options, InterchangeHeader header)` - opens a session in accordance with the options set in [EdifactBuilderOptions](EdifactBuilderOptions-en) `options` and filled in the necessary fields `header`, which in the case of a batch session should have type [BatchInterchangeHeader](BatchInterchangeHeader-en), in the case of interactive - [InteractiveInterchangeHeader](InteractiveInterchangeHeader-en).
- `public async Task BeginGroupAsync(GroupHeader header)` - opens a functional group in accordance with the required fields [GroupHeader](GroupHeader-en) `header`. It is used in cases where the exchange scenario implies this.
- `public async Task DeliverMessageAsync(MessageHeader header, Stream input)` - transmits a message in accordance with the set properties of the `header`, which in the case of a batch session should be of type [BatchMessageHeader](BatchMessageHeader-en), in the case of an interactive one - [InteractiveMessageHeader ](InteractiveMessageHeader-en). The `input` stream must contain an XML file that matches the structure of the [EDIFACT XML document](XMLDocuments-en) and corresponds to the XML schema of the message type specified in the `header`, taking into account the possible use of a customized version if this is specified in the `MessagesSuffixes' property ` options passed when opening a session.
- `public async Task EndGroupAsync()` - closes the currently open functional group.
- `public async Task EndInterchangeAsync()` - closes the current session.

[Review](Review) | [To the top of the page](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactBuilder-en#class-edifactbuilder)