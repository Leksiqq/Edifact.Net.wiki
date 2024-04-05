# Структура скрипта кастомизации

Кастомизация осуществляется с помощью скрипта, представляющего собой XML-схему специальной структуры. 

````
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="script"
    targetNamespace="http://leksi.net/EDIFACT/script"
    elementFormDefault="qualified"
    xmlns="http://leksi.net/EDIFACT/script"
    xmlns:eu="http://leksi.net/EDIFACT/utility"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
>
  <xs:import namespace="http://leksi.net/EDIFACT/utility"/>

  <xs:annotation>
    <xs:appinfo eu:name="messageIdentifier">IFCSUM:D:97B:UN</xs:appinfo>
    <xs:appinfo eu:name="suffix">.2</xs:appinfo>
  </xs:annotation>
...
</xs:schema>
````