### TMIF Format

TMIF is a tab-delimited format that supports a subset of the _mif254_ and _mif300_  XML features sufficient to create Imex-compliant
interaction records. 
TMIF files are composed of a series of lines. Each line starts with a keyword, which is followed by one or more tab-separated parameters. Each line either creates one of the top level record elements (_source_, _interaction_, _participant_), associates 
records as originating from a publication identified by PubMedID (_pmid_) or provides additional annotation for the most recent element. Individual 
_interactions_ are separated by lines starting with _#_. Parameters in **bold** are obligatory.       

| Keyword | Parameters | Example  | Interpretation |
|---      | ---        | ---      | ---            |
| _source_  | **\<database\>**    |  source IntAct  | Creates source element identifying the record as released by IntAct database. |
| _pmid_    | **\<PubMed&nbsp;ID\>**      |  pmid 123456    | Annotates every interaction/experiment in the record as 
| _interaction_ | **\<type\>**<br>**\<method\>**<br>**\<host\>**<br>\<cellType\><br>\<compartment\><br>\<tissue\> | interaction&nbsp;MI:0915(physical)&nbsp;MI:0018(two&nbsp;hybrid)&nbsp;4932| Creates interaction record with interaction type specified by \<type\> and interaction identification method specified by the \<host\> parameters. Interaction type and detection method are provided as CV term identifiers whereas interaction host is specified as NCBI taxon IDs.  Further detailed information about interaction host (cell type, compartment and tissue)may be specified by providing appropriate CV term identifiers. |
| _molecule_ | **\<molecule&nbsp;type\>**<br>**\<identifier\>**<br>**\<stoichiometry\>**<br>**\<host>**<br>\<cellType\><br>\<compartment\><br>\<tissue\>| molecule&nbsp;protein&nbsp;uprot:P60010&nbsp;0&nbsp;4932| Adds a molecule of type \<type\> to the current interaction. \<identifier\> specifies molecule identity. \<stoichiometry\> specifies molecule stoichiometry (_0_denotes unknown/unspecified). \<host\> specifies the host where the molecule was produced. Further detailed information about expression host (cell type, compartment and tissue) may be specified by providing appropriate CV term identifiers. |
| _figure_   |**\<figure&nbsp;number(s)\>** | figure&nbsp;Fig1a | Annotates interaction with information about figure(s)and/or table(s) relevant to the experiemntal evidence. |
| _xref_     | **<database&nbsp;name\>**<br>**\<identifier\>**<br>\<type-cv\>| xref&nbsp;wwpdb&nbsp;3COL| Adds a cross-reference to the most recent interaction, molecule or feature.|
| _exprole_  | **\<cvterm-id\>**<br>\<cvterm-id\><br>...| exprole&nbsp;MI:0000(neutral)| Adds one or more experimental roles to the most recent molecule. |
| _expprep_  | **\<cvterm-id\>**<br>\<cvterm-id\><br>...| expprep&nbsp;MI:0000(purified)|  Adds one or more experimental preparation terms to the most recent molecule.|
| _biorole_  | **\<cvterm-id\>**<br>\<cvterm-id\><br>...| biorole&nbsp;MI:0000(enzyme) | Adds one or more biological roles to the most recent molecule|
| _feature_  | **\<type\>**<br>**\<short&nbsp;label\>**<br>\<name>| feature&nbsp;MI:0000(mutation)&nbsp;p.Ala34His| Adds a named feature of type specified by \<type\> parameter to the most recent molecule. |
| _range_    | **\<start\>**<br>**\<end\>**| range&nbsp;0&nbsp;0<br>range&nbsp;n&nbsp;n<br>range&nbsp;23&nbsp;130|  Adds a range to the most recent feature. Unknown range is specified by `0 0`, N- and C-terminal positions are specified by, respectively, `n n` and `c c`  | 
| _idmethod_ | **\<cvterm-id\>**<br>\<cvterm-id\><br>...| idmethod&nbsp;MI:000(predet)| Adds one or more identification methods to the most recent molecule or feature.|
    
