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
>
  <xs:import namespace="http://leksi.net/EDIFACT/utility"/>

  <xs:annotation>
    <xs:appinfo eu:name="messageIdentifier">IFCSUM:D:97B:UN</xs:appinfo>
    <xs:appinfo eu:name="suffix">.2</xs:appinfo>
  </xs:annotation>
...
</xs:schema>
````
Приведённые выше элементы являются обязательными для каждого скрипта. Элемент аннотации `<xs:appinfo eu:name="messageIdentifier">...</xs:appinfo>` указывает на идентификатор сообщения, которое подвергается кастомизации и записывается точно в том виде, как в сегменте `UNH` в EDIFACT формате:
````
UNA:+.?*'
UNB+UNOZ:1::3+003702011539:30+BTS:30+201027:1155+10122823639495'
UNH+114327495+IFCSUM:D:97B:UN'
BGM+712+SF-01987041+22'
DTM+137:202010271135:203'

````
Элемент аннотации `<xs:appinfo eu:name="suffix">...</xs:appinfo>` задаёт суффикс для кастомизированной схемы. Для приведённого выше примера файл кастомизированной схемы получит имя `IFCSUM.2.xsd` и будет расположен в том же каталоге, что и стандартный файл `IFCSUM.xsd`.


## Редактирование элементов данных
После аннотации с описанием самого скрипта следуют инструкции редактирования элементов данных.
````
<xs:complexType name="{ИМЯ_ЭЛЕМЕНТА_ДАННЫХ}">
  <xs:simpleContent>
    <xs:restriction base="eu:D" [eu:action="clearEnumerations"]>
Content: ([annotation](https://www.w3.org/TR/xmlschema-1/#element-annotation)?, ([simpleType](https://www.w3.org/TR/xmlschema-1/#element-simpleType)?, ([minExclusive](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-minExclusive) | [minInclusive](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-minInclusive) | [maxExclusive](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-maxExclusive) | [maxInclusive](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-maxInclusive) | [totalDigits](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-totalDigits) | [fractionDigits](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-fractionDigits) | [length](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-length) | [minLength](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-minLength) | [maxLength](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-maxLength) | [enumeration](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-enumeration) | [whiteSpace](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-whiteSpace) | [pattern](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/datatypes.html#element-pattern))*))
    </xs:restriction>
  </xs:simpleContent>
</xs:complexType>
````


[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/CustomizerScript-ru#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%81%D0%BA%D1%80%D0%B8%D0%BF%D1%82%D0%B0-%D0%BA%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8)