_`pymex.xml`_ module implements a generic, configurable XML serializer/deserializer. For each 
supported XML file format it utilizes a pair of specification files to map between contents of 
XML-based record and a nested, dictionary-based data structure. The specification files provide 
means for arbitrary conversion between XML element names and python dictionary keys and also 
for removal/creation of XML elements conventionally used to group nested elements into lists. 
They also support internal references to XML elements (as used throughout HUPO-PSI XML formats) 
and provide means for generation of local element indexes at the parse time.

### Usage
     from lxml import etree as ET
     import pymex.xmlrecord
     
     myConfig = { "mif254": {"IN":"defParse254.json",
                           "OUT":"defMif254.json" } }
                
     rec = pymex.xmlrecord.XmlRecord( config = myConfig )
     rec.parseXml( file, 'mif254' )
     recDom = rec.toXml( 'mif254' )
     
     print( ET.tostring(recDom,pretty_print=True).decode("utf-8") )

### Configuration file format
* [parser (deserializer)](https://github.com/IMExConsortium/pymex/wiki/pymex.xmlrecord.parser)
* [serializer](https://github.com/IMExConsortium/pymex/wiki/pymex.xmlrecord.serializer)



