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



[Обзор](Обзор) | [В начало страницы](https://github.com/Leksiqq/Edifact.Net/wiki/EdifactMessageCustomizerCLI-ru#%D0%BA%D0%BB%D0%B0%D1%81%D1%81-edifactmessagecustomizercli)