### TMIF Format

TMIF is a tab-delimited format that supports key features of the _mif254_ and _mif300_  XML. TMIF files are
composed of a series of lines. Each line starts with a keyword followed by one or more parameters separated by tabs.
Each line either creates one of the top level record elements (_source_, _interaction_, _participant_) or annotates
the most recent element. Individual _interactions_ are separated by lines starting with _#_.       

|--- | --- | --- | --- |
| Keyword | Parameters | Example                                | Interpretation |
|---        | ---           | ---                                    |
| _source_  | \<database\>    |  source IntAct  | Creates source element identifying the record as released by IntAct database. |
|---| ---| ---| ---|      
    
