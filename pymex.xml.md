_`pymex.xml`_ module implements a generic, configurable XML serializer/deserializer. Foreach supported 
XML file format it utilizes a pair of specification files to map between contents of XML-based record 
and a nested, python dictionary-based data structure. The specification files provide means for 
arbitrary conversion between XML element names and python dictionary keys and also for removal/creation
of XML elements conventionally used to group nested elements into lists. They also support internal 
references to XML elements (as used throughout HUPO-PSI XML formats) and provide means for generation
of local element indexes at the parse time.

### Usage
     from lxml import etree as ET
     import pymex
     
     config = { "mif254": {"NS_IN":"http://psi.hupo.org/mi/mif",
                           "NS_OUT":{None:"http://psi.hupo.org/mi/mif"},
                           "SERIAL_IN":"defParse254.json",
                           "SERIAL_OUT":"defMif254.json"}
              }  
     rec = pymex.xml.XmlRecord( config )
     rec.parseXml( filename, 'mif254' )  
     print( ET.tostring(rec.toXml('mif254'),pretty_print=True).decode("utf-8") )

### Configuration file format
* [deserializer (parser)](https://github.com/IMExConsortium/pymex/wiki/pymex.xml.deserializer)
* [serializer](https://github.com/IMExConsortium/pymex/wiki/pymex.xml.serializer)



