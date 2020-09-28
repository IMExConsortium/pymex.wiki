### TMIF Format

TMIF is a tab-delimited format that supports a subset of the _mif254_ and _mif300_  XML features sufficient to create Imex-compliant
interaction records. 

TMIF files are composed of a series of lines. Each line starts with a keyword followed by one or more parameters separated 
by tabs. Each line either creates one of the top level record elements (_source_, _interaction_, _participant_) or annotates
the most recent element. Individual _interactions_ are separated by lines starting with _#_.       

| Keyword | Parameters | Example  | Interpretation |
|---      | ---        | ---      | ---            |
| _source_  | \<database\>    |  source IntAct  | Creates source element identifying the record as released by IntAct database. |
| _interaction_ | \<type\>&nbsp;\<method\>&nbsp;\<host>&nbsp;[\<host\>,&nbsp;...] | interaction&nbsp;MI:0915(physical)&nbsp;MI:0018(two&nbsp;hybrid)| Creates interaction record with interaction type specified by \<type\> and interaction identification method specified by one or more \<host\> parameters. |      
| _pmid_    | \<number\>      |  pmid 123456    | Annotates every interaction/experiment in the record as 
    
