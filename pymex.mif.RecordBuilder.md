### TMIF Format

TMIF is a tab-delimited format that supports a subset of the _mif254_ and _mif300_  XML features, sufficient to create Imex-compliant
interaction records. 
TMIF files are composed of a series of lines. Each line starts with a keyword, which is followed by one or more tab-separated parameters. Each line either creates one of the top level record elements (_source_, _interaction_, _participant_), associates 
records as originating from a publication identified by PubMedID (_pmid_) or provides additional annotation for the most recent element. Individual 
_interactions_ are separated by lines starting with _#_. Parameters in **bold** are obligatory.  `cvid` terms can be specified by providing 
[OLS](https://www.ebi.ac.uk/ols)-recognizable CV terms that may be followed by the term name ( eg `MI:0915(physical association)`).  Note, that CV terms names are used only to improve file readability - the formally correct term names are retrieved directly from [OLS](https://www.ebi.ac.uk/ols).      

| Keyword | Parameters | Example  | Interpretation |
|---      | ---        | ---      | ---            |
| _source_  | **\<database\>**    |  source IntAct  | Creates source element that identifies interaction records as released/maintained by one of the interaction databases. Currently only DIP, IntAct and MINT databases are recognized.|
| _pmid_    | **\<PubMed&nbsp;ID\>**      |  pmid 123456    | Annotates every interaction/experiment in the record as 
| _interaction_ | **\<cvid(type)\>**<br>**\<cvid(method)\>**<br>**\<taxid(host)\>**<br>\<cvid(cellType)\><br>\<cvid(compartment)\><br>\<cvid(tissue)\> | interaction&nbsp;MI:0915(physical)&nbsp;MI:0018(two&nbsp;hybrid)&nbsp;4932| Creates interaction record with interaction type specified by \<type\> and interaction identification method specified by the \<host\> parameters. Interaction type and detection method are provided as CV term identifiers whereas interaction host is specified as NCBI taxon IDs.  Further detailed information about interaction host (cell type, compartment and tissue)may be specified by providing appropriate CV term identifiers. |
| _molecule_ | **\<cvid(molecule&nbsp;type)\>**<br>**\<identifier\>**<br>**\<stoichiometry\>**<br>**\<taxid(exphost)**:taxid(orghost)**>**<br>\<cvid(cellType)\><br>\<cvid(compartment)\><br>\<cvid(tissue)\>| molecule&nbsp;MI:0326(protein)&nbsp;uprot:P60010&nbsp;0&nbsp;4932| Adds a molecule of type \<type\> to the current interaction. \<identifier\> specifies molecule identity. \<stoichiometry\> specifies molecule stoichiometry ( _0_ denotes unknown/unspecified). \<exphost\> specifies the host where the molecule was produced. Optionally, \<orghost\> can be used to specify/override the species of origin of the molecule. Further detailed information about expression host (cell type, compartment and tissue) may be specified by providing appropriate CV term identifiers. |
| _figure_   |**\<figure&nbsp;number(s)\>** | figure&nbsp;Fig1a | Annotates interaction with information about figure(s)and/or table(s) relevant to the experiemntal evidence. |
| _xref_     | **<database&nbsp;name\>**<br>**\<identifier\>**<br>\<xref-type\><br>\<xref-type-id\>| xref&nbsp;wwpdb&nbsp;3COL<br>xref&nbsp;complex&nbsp;portal CPX-3802&nbsp;complex-component&nbsp;MI:2284| Adds a cross-reference to the most recent interaction, molecule or feature. Optional \<xref-type\> and \<xref-type-id\> parameters may specify cross-reference type other then identity.|
| _exprole_  | **\<cvid(role)\>**<br>\<cvid(role)\><br>...| exprole&nbsp;MI:0497(neutral)<br>exprole&nbsp;MI:0496(bait)<br>exprole&nbsp;MI:0498(prey).| Adds one or more experimental roles to the most recent molecule. |
| _expprep_  | **\<cvid(expprep)\>**<br>\<cvid(expprep)\><br>...| expprep&nbsp;MI:0350(purified)|  Adds one or more experimental preparation terms to the most recent molecule.|
| _biorole_  | **\<cvid(role)\>**<br>\<cvid(role)\><br>...| biorole&nbsp;MI:0501(enzyme) | Adds one or more biological roles to the most recent molecule|
| _feature_  | **\<cvid(type)\>**<br>**\<short&nbsp;label\>**<br>\<name>| feature&nbsp;MI:0118(mutation)&nbsp;p.Ala34His| Adds a named feature of type specified by \<type\> parameter to the most recent molecule. |
| _range_    | **\<start\>**<br>**\<end\>**| range&nbsp;0&nbsp;0<br>range&nbsp;n&nbsp;n<br>range&nbsp;23&nbsp;130|  Adds a range to the most recent feature. Unknown range is specified by `0 0`, N- and C-terminal positions are specified by, respectively, `n n` and `c c`  | 
| _idmethod_ | **\<cvid(method)\>**<br>\<cvid(method)\><br>...| idmethod&nbsp;MI:0396(predetermined)&nbsp;MI:0113(western)| Adds one or more identification methods to the most recent molecule or feature.|
|_seq_       |**\<sequence\>** \<newsequence\>                | seq&nbsp;    GIGAILKVLS TGLPALISWI KRKRQE<br>seq&nbsp;K&nbsp;R| Specifies sequence of the interactor or, if present within range block, its original and new sequence. |                 
    
