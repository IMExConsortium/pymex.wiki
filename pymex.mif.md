_`pymex.mif`_ module provides a simple API for accessing information stored in HUPO-PSI XML (MIF) files. 
It currently supports all features of the MIF 2.5.4 format and the features of MIF 3.0.0 that are used in
the files distributed by the members of the [Imex Consortium](https://www.imexconsortium.org/). It uses
[`pymex.xmlrecord`](https://github.com/IMExConsortium/pymex/wiki/pymex.xml) module to convert between MIF files 
and a nested, dictionary-based records and a set of classes, which provide simplified access to record
fields. 

### Usage
    from lxml import etree as ET
    import pymex.mif
 
    rec = pymex.mif.Record()
    rec.parseMif( file, 'mif254' )
    
    for interaction in rec.interactions:
       print( "Interaction type:",interaction.type.label )
       print( "Participant count:", len(interaction.participants))
       for participant in interaction.participants:   
          print(" Participant:",participant.interactor.label)
          print("   Host:", participant.interactor.host.label)
          print("   Type:", participant.interactor.type.label)
          print("   Sequence:", participant.interactor.sequence)
    
    recDom = rec.toMif( 'mif300' )
    print( ET.tostring(recDom,pretty_print=True).decode("utf-8") )

### Data Model
Although more complicated use cases are possible, conventionally, each interaction record extracted 
from a MIF file describes a single experiment that supports interaction between two or more molecules, 
as specified in a series of publications \[[Hermjakob2004](https://pubmed.ncbi.nlm.nih.gov/14755292/)\],
\[[Kerrien2012](https://pubmed.ncbi.nlm.nih.gov/17925023/)\], \[[Sivade-Dummossou2018](https://pubmed.ncbi.nlm.nih.gov/29642841/)\], which describes consecutive versions of the format. Currently,  _`pymex.mif`_ supports all elements of the MIF254 specification and these novel elements introduced by MIF300 that are used in the records released by the [Imex Consortium](https://www.imexconsortium.org/) and the [Complex Portal](https://www.ebi.ac.uk/complexportal).     

### Methods
_`pymex.mif.Record.parseMif( file, ver='mif254')`_ - parses a mif file (possibly compressed), specified through a filename, URL or a file-like object. By default, MIF254 input is expected. Optional ver='mif300' argument should be used to parse MIF300 compliant files.    

_`pymex.mif.Record.toMif( ver='mif254')`_ - returns DOM (xml) representation of the parsed file. A call to _toMif()_ that specifies MIF version different from the one used for parsing will result in format conversion. The elements not supported by the output format will be omitted.         

_`pymex.mif.Interaction.expand( mode='spoke')`_ - returns a list of binary interactions generated through a binary expansion (spoke or matrix model) of multi-protein interaction.   


### Selected Properties

Once parsed, a MIF file is converted into _`pymex.mif.Record`_ object providing a read-only access to all fields of individual
interaction records.

###### Interactions 

_`rec.interactions`_ - a list of interactions extracted from the parsed file. 

_`rec.interactions[<n>].interaction.type`_ - interaction type of the _n-th_ interaction. _`interaction.type`_ properties (label, name, xrefs) provide full access to the corresponding controlled vocabulary term.   

_`rec.interactions[<n>].interaction.imexid`_ - Imex Consortium identifier of the interaction (unique to the interaction-  experiment pair).  

_`rec.interactions[<n>].interaction.source`_ - information about the bioinformatics resource (most often a database), which published the interaction record. Properties (label, name, xrefs, releasedate, attribs) provide information about the resource.   

###### Experiments

_`rec.interactions[<n>].experiments`_ - a list of experiments (most often just one item long) that support _n-th_ 
interaction. Properties (method, hosts) provide access to the details of the experiment description.  

_`rec.interactions[<n>].experiment`_ - convenience property referring to the first (and most often the only) 
experiment supporting _n-th_ interaction.

_`rec.interactions[<n>].experiment.method`_ - interaction detection method. _`experiment.method`_ properties (label, name, xrefs, primaryRef, secondaryRef) provide full access to the corresponding controlled vocabulary term.     

_`rec.interactions[<n>].experiment.hosts`_ - a list of interaction hosts.

_`rec.interactions[<n>].experiment.host`_ - convenience property referring to the first (and most often the only) experiment host. Properties (label, name, taxid, xrefs, primaryRef, secondaryRef, cellType, compartment, tissue)  provide full access to hostorganism including, when available, information on tissue, cell type, and cellular compartment.     

  _`experiment.method`_ properties (label, name, xrefs, primaryRef, secondaryRef) provide full access to the corresponding controlled vocabulary term.     
   
###### Participants

_`rec.interactions[<n>]participants`_ - a list of molecules participating in the _n-th_ interaction.

_`rec.interactions[<n>]participants[<m>].interactor`_ - the description of the reference form of 
the _m-th_ molecule participating in the _n-th_ interaction. Provides, when available in the 
record, access to properties corresponding to molecule type, name, organism of origin, sequence 
and to cross-references.  

_`rec.interactions[<n>]participants[<m>].exproles`_ - a list of experimental roles (eg, bait or
 prey) of the _m-th_ molecule participating in the _n-th_ interaction.  _`exproles[<r>]`_ properties 
(label, name, xrefs) provide full access to the corresponding controlled vocabulary term.

 _`rec.interactions[<n>]participants[<m>].exprole`_ - a convenience property referring to 
the first (and most often the only) experimental role of the participant.     

_`rec.interactions[<n>]participants[<m>].bioroles`_ - a list of biological roles (eg, enzyme, enzyme
target ) of the _m-th_ molecule participating in the _n-th_ interaction. _`bioroles[<r>]`_ properties
(label, name, xrefs) provide full access to the corresponding controlled vocabulary term. 

 _`rec.interactions[<n>]participants[<m>].biorole`_  - a convenience property referring to the first 
(and most often the only) biological role of the participant.     

###### Features

_`rec.interactions[<n>]participants[<m>].features`_ - a list of sequence features reported for a given
participant. Properties (type, ranges, methods, attribs) provide full access to feature description as 
specified in the  MIF specification.  

### MIF Builder

[`pymex.mif.RecordBuilder().build( file )`](https://github.com/IMExConsortium/pymex/wiki/pymex.mif.RecordBuilder) takes 
as input a tab delimited description of the interaction records 
[_tmif_](https://github.com/IMExConsortium/pymex/wiki/pymex.mif.RecordBuilder) to return `pymex.mifRecord` ready to be 
serialized into _mif254_ or _mif300_ files.   

