_`pymex.xmlrecord`_ deserializer (parser) configuration file (json format) is composed of a series of rules that define the way in which elements of the incoming XML file are processed. In addition, configuration file can define the namespace of the incoming file.

###### Namespace Rules 

| Rule Name | Rule Contents | Example                                |
|---        | ---           | ---                                    |
| \"\@NS\"  | \<string\>    |    "@NS":"http\://psi.hupo.org/mi/mif" |      
    
Currently, only one namespace rule is allowed.

###### Element Rules

| Rule Name | Rule Contents | Example                                |
|---        | ---           | ---                                    |
| \"\<element name\>\"  | { "\<context element name \>": {\<storage rule\>}, "\<context element name\>": {\<storage rule\>}, ... }  |  "value": {"*":{"wrapper":true}}  | 

Each element rule lists a series of storage rules, each applicable when a given element is a child of the specified context element. Storage rule for a wildcard context ("\*") can be used as a fallback, in case none of the specific contexts is matched. In a similar manner, a wildcard rule ("\*") is applicable to elements which do not match any specific rule.       

###### Storage Rules

Storage rules are composed of a series of key:value pairs that specify how to extract the value of the current element and where to store it.    

| Rule Key     | Rule Value                 |Example           | Interpretation |          
|---           | ---                        | ---              | ---            |
| "complex"    | true\|false                | "complex":true   | If `true` store the value as a dictionary. Otherwise store it as a string. |
|  "name"      | "\<string\>"\|null         | "name":"host"    | If not `null`, use the string as the key to store the value of the element. Otherwise use element name. If value contains  `@`,`/` or `.` characters, it is interpreted as `xpath` expression containing a pointer to the element\'s key|               
|  "store"     | "direct"\|"list"\|"index"  | "store":"list"   | `direct` - store as a single value, `list` - store as list entry, `index` - store  in dictionary, using ikey (below) as the key    |
|  "reference" |  \"\<path\>\"\|null       | "reference":"/entrySet/entry/experimentList" | When set, the current value is retrieved from the dictionary along the path using the value of the current element as the key. |
|  "ikey"      | \"\<element name\"\|\"@\<attribute name\>\"    | "ikey":"@id" | Specifies the element or attribute to use as the index key.|
|  "wrapper"   |  true\|false         |  "wrapper":true  | Skips the current element and directly processes its children.          |
|  "post"      | "\<string\>"         |  "post":"stconvert" | Points to application-specific method executed after parsing of the current element.| 

