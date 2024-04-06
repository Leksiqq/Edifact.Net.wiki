**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class InterchangeEventArgs
Event handler argument [InterchangeEventHandler](InterchangeEventHandler-en) - the beginning or end of the session.

## Properties
- `public EventKind EventKind { get; }` - indication of the beginning or end of the session (see [EventKind](EventKind-en)).
- `public InterchangeHeader? Header { get; }` - title of the current session. In the case of a batch session, it is of type [BatchInterchangeHeader](BatchInterchangeHeader-en), in the case of an interactive session - [InteractiveInterchangeHeader](InteractiveInterchangeHeader-en).


[Review](Review)