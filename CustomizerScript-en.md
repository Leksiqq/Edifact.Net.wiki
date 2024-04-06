**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Customization script structure

Customization is carried out using a script, which is an XML schema of a special structure.

````
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="script"
     targetNamespace="http://leksi.net/EDIFACT/script"
     elementFormDefault="qualified"
     xmlns="http://leksi.net/EDIFACT/script"
     xmlns:eu="http://leksi.net/EDIFACT/utility"
     xmlns:xs="http://www.w3.org/2001/XMLSchema"
>
   <xs:import namespace="http://leksi.net/EDIFACT/utility"/>

   <xs:annotation>
     <xs:appinfo eu:name="messageIdentifier">IFCSUM:D:97B:UN</xs:appinfo>
     <xs:appinfo eu:name="suffix">.2</xs:appinfo>
   </xs:annotation>
...
</xs:schema>
````
The above elements are required for every script. The annotation element `<xs:appinfo eu:name="messageIdentifier">...</xs:appinfo>` indicates the message identifier, which is customized and written exactly as in the `UNH` segment in EDIFACT format:
````
UNA:+.?*'
UNB+UNOZ:1::3+003702011539:30+BTS:30+201027:1155+10122823639495'
UNH+114327495+IFCSUM:D:97B:UN'
BGM+712+SF-01987041+22'
DTM+137:202010271135:203'

````
The annotation element `<xs:appinfo eu:name="suffix">...</xs:appinfo>` specifies the suffix for the custom schema. For the example above, the custom schema file will be named `IFCSUM.2.xsd` and will be located in the same directory as the standard `IFCSUM.xsd` file.


## Editing data items
After the annotation describing the script itself, instructions for editing data elements follow.
````
<xs:complexType name="{DATA_ELEMENT_NAME}">
   <xs:simpleContent>
     <xs:restriction base="eu:D" [eu:action="clearEnumerations"]>
       {CONTENT: normal xs:restriction element content}
     </xs:restriction>
   </xs:simpleContent>
</xs:complexType>
````
The above `CONTENT` replaces the corresponding content in the original type definition, except for `xs:enumeration` elements: the `eu:action="clearEnumerations`` attribute must be used on the `xs:restriction` element for replacement. Otherwise, the `xs:enumeration` elements are added.

## Editing the tree of segments and groups of segments
The following are instructions for editing the tree of segments and groups of segments.
````
<xs:element name="{SEGMENT_OR_GROUP_NAME}" [eu:action="remove" | eu:action="removeUntilNext"]/>
````
or
````
<xs:element name="{GROUP_NAME}">
   <xs:conplexType>
     <xs:sequence>
       <xs:element name="{SEGMENT_OR_GROUP_NAME}" [eu:action="remove" | eu:action="removeUntilNext"]/>
       ...
     </xs:sequence>
   </xs:conplexType>
</xs:element>

````
The first option applies to segments that are not part of groups and any groups that are deleted entirely. The second is for removing segments from a group.
The `eu:action="remove"` attribute indicates that the element containing it will be removed, and the `eu:action="removeUntilNext"` attribute indicates that the element containing it and all subsequent elements up to the next one, excluding it, or until the end will be removed content if the containing element is the last in the sequence.

Below are links to the script and visualizations of standard and custom schemes.
- [script](https://leksiqq.github.io/Edifact/script.IFCSUM.D97B.2.xsd)
- [visualization of standard IFCSUM:D:97B:UN](https://leksiqq.github.io/Edifact/IFCSUM.html)
- [visualization of customized IFCSUM:D:97B:UN](https://leksiqq.github.io/Edifact/IFCSUM.2.html)

[Review](Review) | [To the top of the page](https://github.com/Leksiqq/Edifact.Net/wiki/CustomizerScript-en#customization-script-structure)