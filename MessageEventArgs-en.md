**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class MessageEventArgs 
Event handler argument [MessageEventHandler](MessageEventHandler-en) - the beginning or end of the message.

## Properties
- `public EventKind EventKind { get; }` - an indication of the beginning or end of a message (see [EventKind](EventKind-en)).
- `public MessageHeader? Header { get; }` - title of the current message. In the case of a batch session, it is of type [BatchMessageHeader](BatchInterchangeHeader-en), in the case of an interactive session, it is [InteractiveMessageHeader](InteractiveMessageHeader-en).




[Review](Review)