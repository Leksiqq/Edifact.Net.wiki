**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class Formats

Utility for parsing date/time encoded in EDIFACT in numbered formats.

## Methods

- `static public DateTime ParseDateTime(string data, string format)` - returns the date/time encoded in the string `data` in `format`.

## Example
````
DTM+133:202010262105:203'
````
date/time `202010262105` in `203` format will be decoded into `DateTime` with value `2020-10-26T21:05:00`.

[Review](Review)