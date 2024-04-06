**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Net.Leksi.Edifact
The **Net.Leksi.Edifact** library is designed to convert messages from the EDIFACT format to XML and vice versa. The library also contains a number of utilities for creating a working environment.

All classes are contained in the `Net.Leksi.Edifact` namespace.

[Library composition](https://github.com/Leksiqq/Edifact.Net/wiki/%D0%9E%D0%B1%D0%B7%D0%BE%D1%80#%D1%81%D0%BE %D1%81%D1%82%D0%B0%D0%B2-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5% D0%BA%D0%B8)

The following functionality is available.

* [EdifactDownloaderCLI](EdifactDownloaderCLI-en): preparation of a command line application for downloading specifications from the site [UNECE](https://unece.org/) with converting them into a set of XML schemas, which are subsequently used as a *grammar *, and to check data and structure restrictions for the translator between formats.
* [EdifactMessageCustomizerCLI](EdifactMessageCustomizerCLI-en): preparation of a command line application for editing the specification of a standard message (*customization*) for the needs of an agreed exchange between specific parties. This includes reducing the set of segments used and changing data limits.
* [EdifactMessageVisualizerCLI](EdifactMessageVisualizerCLI-en): template command line application for visualizing the specification of a standard or abbreviated message in the form of a tree of segments and groups of segments.
* [EdifactParser](EdifactParser-en): translation of the incoming flow of the exchange session (interchange) into events:
     - start of the session;
     - beginning of the functional group (if any);
     - the beginning of the message, the handler must provide a stream for writing the XML document received from the message;
     - end of message;
     - end of the functional group (if any);
     - end of the session.
* [EdifactBuilder](EdifactBuilder-en): broadcasting calls of the corresponding methods to the specified outgoing stream of the exchange session:
     - start of the session;
     - beginning of the functional group (if any);
     - message transmission, the sender provides a stream to read the XML document for translation into the message;
     - end of the functional group (if any);
     - end of the session.
* [EdifactParserCLI](EdifactParserCLI-en): template command line application for translating the exchange file into XML files.

In addition to the library, the working environment includes a directory of XML schemas containing schemas obtained from downloaded specifications, as well as custom schemas. [More details...](SchemasRoot-en)

Customization is carried out using a script, which is an XML schema of a special structure. [More...](CustomizerScript-en)

The structure of XML documents is described [Here](XMLDocuments-en).

## Contents of the library
### Obtaining specifications
* [EdifactDownloaderCLI](EdifactDownloaderCLI-en) - preparation of a command line application for downloading specifications from the site [UNECE](https://unece.org/) with their conversion into a set of XML schemas, which are subsequently used as a *grammar *, and to check data and structure restrictions for the translator between formats.
### XML structure
* [Structure of XML documents](XMLDocuments-en).
### Customization
* [EdifactMessageCustomizerCLI](EdifactMessageCustomizerCLI-en) - a template class for a command line application for customization.
* [Customization script structure](CustomizerScript-en)
### Visualization
* [EdifactMessageVisualizerCLI](EdifactMessageVisualizerCLI-en) - a template class for a command line application for visualizing the message tree at the level of segments and segment groups.
### Translation from EDIFACT to XML
* [EdifactParserOptions](EdifactParserOptions-en) - class of translator options from EDIFACT to XML.
* [EdifactParser](EdifactParser-en) - translator class from EDIFACT to XML.
* [EdifactParserCLI](EdifactParserCLI-en) - a template class for a command line application for translation from EDIFACT to XML.
* [EventKind](EventKind-en) - enumeration: the beginning or end of the broadcast state.
* [InterchangeEventArgs](InterchangeEventArgs-en) - argument to the event handler for the start and end of the session.
* [InterchangeEventHandler](InterchangeEventHandler-en) - event handler for the start and end of the session.
* [GroupEventArgs](GroupEventArgs-en) - argument to the event handler for the start and end of a functional group.
* [GroupEventHandler](GroupEventHandler-en) - event handler for the start and end of a functional group.
* [MessageEventArgs](MessageEventArgs-en) - argument to the event handler for the start and end of the message.
* [MessageEventHandler](MessageEventHandler-en) - event handler for the start and end of a message.
### Translation from XML to EDIFACT
* [EdifactBuilderOptions](EdifactBuilderOptions-en) - class of translator options from XML to EDIFACT.
* [EdifactBuilder](EdifactBuilder-en) - translator class from XML to EDIFACT.
### Header classes
These are types that correspond to the EDIFACT header and trailer system types.
* [BatchInterchangeHeader](BatchInterchangeHeader-en) - batch session header, corresponds to the `UNB` segment.
* [BatchMessageHeader](BatchMessageHeader-en) - header reportedpacket session, corresponds to the `UNH` segment.
* [GroupHeader](GroupHeader-en) - functional group header, corresponds to the `UNG` segment.
* [InteractiveInterchangeHeader](InteractiveInterchangeHeader-en) - interactive session header, corresponds to the `UIB` segment.
* [InteractiveMessageHeader](InteractiveMessageHeader-en) - message header of the interactive session, corresponds to the `UIH` segment.
### Header Property Classes
* [SyntaxIdentifier](SyntaxIdentifier-en) - class corresponding to the system composite type `S001`.
* [Identification](Identification-en) - a class corresponding to the system composite types `S016`, `S017`, `S018`, `S305`.
* [PartyIdentification](PartyIdentification-en) - a class corresponding to the system composite types `S002`, `S003`, `S006`, `S007`.
* [MessageIdentification](MessageIdentification-en) - a class corresponding to the system composite types `S009`, `S306`, also used for the combination of components `0038` and `S008` of the `UNG` segment (functional group header).
* [BatchStatusOfTransfer](BatchStatusOfTransfer-en) - class corresponding to the system composite type `S010`.
* [DateTimeOfEvent](DateTimeOfEvent-en) - a class corresponding to the system composite types `S004`, `S300`.
* [DialogueReference](DialogueReference-en) - class corresponding to the system composite type `S302`.
* [InteractiveStatusOfTransfer](InteractiveStatusOfTransfer-en) - class corresponding to the system composite type `S301`.
* [ReferenceOrPasswordDetails](ReferenceOrPasswordDetails-en) - class corresponding to the system composite type `S005`.
* [TransactionReference](TransactionReference-en) - class corresponding to the system composite type `S303`.
### Miscellaneous
* [IStreamFactory](IStreamFactory-en) - factory interface for unified receipt of I/O streams in different environments.
* [LocalFileStreamFactory](LocalFileStreamFactory-en) - implementation of the [IStreamFactory](IStreamFactory-en) interface for the local file system.
* [Formats](Formats-en) - a class to facilitate the use of some numbered formats from the EDIFACT specification.


[Back to top](https://github.com/Leksiqq/Edifact.Net/wiki/Review#netleksiedifact)