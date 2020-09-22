_`pymex.mif`_ module provides a simple API for accessing information stored in HUPO-PSI XML (MIF) files. 
It currently supports all features of the MIF 2.5.4 format and the features of MIF 3.0.0 that are used in
the files distributed by the members of [the Imex Consortium](https://www.imexconsortium.org/). It utilizes
[`pymex.xml`](https://github.com/IMExConsortium/pymex/wiki/pymex.xml) module to convert between MIF files 
and a nested, dictionary-based records and a set of classes, which provide simplified access to record
fields. 

### Usage
    from lxml import etree as ET
    import pymex.mif
 
    rec = pymex.mif.Record()
    rec.parseMif( filename, 'mif254' )
    recDom = rec.toMif( 'mif300' )
 
    print( ET.tostring(recDom,pretty_print=True).decode("utf-8") )
    for iteraction in rec.interactions:
       print( "Interaction type:",interaction.type.label )
       print( "Participant count:", len(interaction.participants))
       for participant in interaction.participants:   
          print(" Participant:",participant.interactor.label)
          print("   Host:", participant.interactor.host.label)

### Data Model

### Methods




