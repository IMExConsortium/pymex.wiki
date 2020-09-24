_`pymex.xmlrecord`_ serializer configuration file (json format) are composed of a series of rules that define what XML elements are created during depth-first traversal of the record data tree. The configuration file also defines lxml-style namespace dictionary and the root element of the created XML file.

###### Namespace Definition

| Definition Name | Definition Contents | Example |
| ---             | ---                | ---     |
| "@NS"           | {"\<prefix\>":"\<namespace\>", "\<prefix\>":"\<namespace\">,...|  "@NS":{"mif":"http\://psi.hupo.org/mi/mif"} |

Only one namespace definition is allowed. "\*" denotes default (tag-less) namespace.

###### Root Element Definition   
| Definition Name | Definition&nbsp;Contents | Example |
| ---             | ---                | ---     |
| "@ROOT"         | {"name":"\<string\>", "attribute":{ "\<name\>":"\<value\>",...}| "@ROOT": { "name":"entrySet","attribute":{"level":"2", "version":"5", "minorVersion":"4" }} |

The root element definition specifies its name and, if needed, one or more attributes. Only one root element definition is allowed. 

###### Element Definition
| Definition Name        | Definition&nbsp; Contents | Example |
| ---                    | ---                | ---     |
| "\<definition name\>"  | [\<child definition\>, ... ] | "source":[ {"value":"names", "type":"names"}, "source":[ {"value":"names", "type":"names"}, ...] |  

