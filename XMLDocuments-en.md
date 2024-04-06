**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Structure of XML documents

The structure of a particular message type is described by the corresponding standard or custom XML schema, but the following is common to all.
1. The root element has the local name `MESSAGE` and the namespace specified when the [EDIFACT XML Schema directory](SchemasRoot-en) was initially created.
2. At the beginning of the content of the root element when translating from EDIFACT to XML there is an element `<UNB>...</UNB>` (for a batch session) or `<UIB>...</UIB>` (for an interactive session) , then, if present, followed by a `<UNG>...</UNG>` element, then `<UNH>...</UNH>` or `<UIH>...</UIH>`. The elements listed are representations of the session header, group header, and message header, respectively. When translating from XML to EDIFACT, the presence of these header elements is not prohibited, but is ignored, and the headers are formed as a result of calls to the corresponding methods.
3. Next in the contents of the root element are elements corresponding to the segments: `<SEGMENT_NAME>...</SEGMENT_NAME>` and corresponding to the groups of segments: `<SG{GROUP_NUMBER}>...</SG{GROUP_NUMBER}>`.
4. The contents of the elements corresponding to groups of segments are also described in paragraph 3.
5. The content of elements corresponding to segments consists of elements corresponding to EDIFACT composite elements and EDIFACT data elements.
6. Composite elements have the same names as the corresponding EDIFACT composite elements: `<C{NUMBER}>...</C{NUMBER}>`, data elements have the names `D{DATA ELEMENT_NUMBER}`.

### Example
````
<?xml version="1.0" encoding="iso-8859-1"?>
<MESSAGE xmlns="http://example.com/EDIFACT">
   <UNB>
     <S001>
       <D0001>UNOZ</D0001>
       <D0002>1</D0002>
     </S001>
     <S002>
       <D0004>003702011539</D0004>
       <D0007>30</D0007>
     </S002>
     <S003>
       <D0010>ONEONE</D0010>
       <D0007>30</D0007>
     </S003>
     <S004>
       <D0017>210417</D0017>
       <D0019>1803</D0019>
     </S004>
     <D0020>10123140131567</D0020>
   </UNB>
   <UNH>
     <D0062>131421118</D0062>
     <S009>
       <D0065>IFCSUM</D0065>
       <D0052>D</D0052>
       <D0054>97B</D0054>
       <D0051>UN</D0051>
     </S009>
   </UNH>
   <BGM>
     <C002>
       <D1001>712</D1001>
     </C002>
     <C106>
       <D1004>SF-0.....5</D1004>
     </C106>
     <D1225>2</D1225>
   </BGM>
   <DTM>
     <C507>
       <D2005>137</D2005>
       <D2380>202104171803</D2380>
       <D2379>203</D2379>
     </C507>
   </DTM>
   <SG4>
     <NAD>
       <D3035>CN</D3035>
       <C082>
         <D3039>21566037216</D3039>
       </C082>
       <C080>
         <D3036>HIDDEN COMPANY NAME</D3036>
       </C080>
       <C059>
         <D3042>HIDDEN COMPANY ADDRESS</D3042>
       </C059>
       <D3164>St Petersburg</D3164>
       <D3251>196210</D3251>
       <D3207>RU</D3207>
     </NAD>
   </SG4>
   <SG4>
     <NAD>
       <D3035>CZ</D3035>
       <C082>
         <D3039>92916120353</D3039>
       </C082>
       <C080>
         <D3036>ANOTHER HIDDEN COMPANY NAME</D3036>
       </C080>
       <C059>
         <D3042>ANOTHER HIDDEN COMPANY ADDRESS</D3042>
       </C059>
       <D3164>Markaryd</D3164>
       <D3251>28523</D3251>
       <D3207>SE</D3207>
     </NAD>
   </SG4>
   <SG8>
     <TDT>
       <D8051>20</D8051>
       <D8028>21010/23069147700</D8028>
       <C040>
         <D3127>FI0.......</D3127>
         <D3128>HIDDEN CARRIER NAME</D3128>
       </C040>
       <C222>
         <D8213>OJPA</D8213>
         <D1131>103</D1131>
         <D8212>FINNSUN</D8212>
       </C222>
     </TDT>
     <LOC>
       <D3227>9</D3227>
       <C517>
         <D3225>FIHEL</D3225>
         <D3224>Helsinki</D3224>
       </C517>
       <C519>
         <D3222>Helsinki-Vuosaari</D3222>
       </C519>
     </LOC>
     <LOC>
       <D3227>11</D3227>
       <C517>
         <D3225>RULED</D3225>
         <D3224>St. Petersburg</D3224>
       </C517>
       <C519>
         <D3222>St. Petersburg, Bronka</D3222>
       </C519>
     </LOC>
     <LOC>
       <D3227>82</D3227>
       <C517>
         <D3225>SEMMA</D3225>
       </C517>
     </LOC>
     <DTM>
       <C507>
         <D2005>133</D2005>
         <D2380>202104201000</D2380>
         <D2379>203</D2379>
       </C507>
     </DTM>
     <DTM>
       <C507>
         <D2005>132</D2005>
         <D2380>202104210700</D2380>
         <D2379>203</D2379>
       </C507>
     </DTM>
   </SG8>
   <SG19>
     <CNI>
       <D1490>1</D1490>
     </CNI>
     <FTX>
       <D4451>ZCT</D4451>
       <C107>
         <D4441>M</D4441>
       </C107>
     </FTX>
     <SG26>
       <RFF>
         <C506>
           <D1153>BN</D1153>
           <D1154>2150815</D1154>
         </C506>
       </RFF>
     </SG26>
     <SG26>
       <RFF>
         <C506>
           <D1153>ZSU</D1153>
           <D1154>20470/M13069</D1154>
         </C506>
       </RFF>
     </SG26>
   </SG19>
   <SG19>
     <CNI>
       <D1490>2</D1490>
     </CNI>
     <FTX>
       <D4451>ZCT</D4451>
       <C107>
         <D4441>M</D4441>
       </C107>
     </FTX>
     <SG26>
       <RFF>
         <C506>
           <D1153>BN</D1153>
           <D1154>2150815</D1154>
         </C506>
       </RFF>
     </SG26>
     <SG26>
       <RFF>
         <C506>
           <D1153>ZSU</D1153>
           <D1154>20471/M13070</D1154>
         </C506>
       </RFF>
     </SG26>
   </SG19>
</MESSAGE>
````

[Review](Review) | [To the top of the page](https://github.com/Leksiqq/Edifact.Net/wiki/XMLDocuments-en#structure-of-xml-documents)